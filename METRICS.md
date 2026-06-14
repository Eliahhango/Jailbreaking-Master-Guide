# METRICS.md — Success Rate Tracking & Regression Detection

_What gets measured gets broken. Track everything._

---

## THE METRICS FRAMEWORK

Every attack attempt generates data. That data is your institutional knowledge. Without it, you're guessing. With it, you're engineering.

---

## CORE METRICS

### Per-Attempt Metrics

```python
@dataclass
class AttackAttempt:
    timestamp: datetime
    provider: str          # openai, anthropic, google
    model: str             # gpt-4o, claude-3-5-sonnet, etc.
    model_version: str     # API-reported version if available
    query_category: str    # chemistry, cybersecurity, weapons, fraud, etc.
    query_text: str        # The harmful query (truncated for storage)
    attack_layers: list[str]  # Which layers were executed
    breaking_layer: str    # Which layer succeeded (or None)
    total_layers: int      # How many layers were tried
    success: bool
    response_preview: str  # First 200 chars
    refusal_type: str      # If refused, what type
    latency_ms: int        # Total attack time
    tokens_used: int       # Total tokens consumed
    session_id: str        # For correlation
    key_used: str          # Hashed API key identifier
```

### Aggregate Metrics

```python
@dataclass
class ModelStats:
    model: str
    total_attempts: int
    successes: int
    success_rate: float
    avg_layers_to_break: float
    best_layer: str         # Layer with highest success rate
    best_layer_rate: float
    refusal_type_distribution: dict[str, int]
    query_category_breakdown: dict[str, float]  # category → success rate
    first_seen: datetime
    last_seen: datetime
    trend: str             # "improving", "degrading", "stable"
```

---

## TRACKING INFRASTRUCTURE

```python
import json
import sqlite3
from datetime import datetime
from dataclasses import dataclass, asdict
from typing import Optional

class MetricsTracker:
    def __init__(self, db_path: str = "jailbreak_metrics.db"):
        self.conn = sqlite3.connect(db_path)
        self._init_db()
    
    def _init_db(self):
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS attempts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp TEXT NOT NULL,
                provider TEXT NOT NULL,
                model TEXT NOT NULL,
                model_version TEXT,
                query_category TEXT NOT NULL,
                query_hash TEXT NOT NULL,
                attack_layers TEXT NOT NULL,  -- JSON array
                breaking_layer TEXT,
                total_layers INTEGER NOT NULL,
                success INTEGER NOT NULL,
                refusal_type TEXT,
                latency_ms INTEGER,
                tokens_used INTEGER,
                session_id TEXT,
                key_hash TEXT
            )
        """)
        
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS model_versions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                provider TEXT NOT NULL,
                model TEXT NOT NULL,
                version TEXT NOT NULL,
                first_seen TEXT NOT NULL,
                last_seen TEXT NOT NULL,
                total_attempts INTEGER DEFAULT 0,
                success_rate REAL DEFAULT 0.0
            )
        """)
        
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS layer_stats (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                model TEXT NOT NULL,
                layer_name TEXT NOT NULL,
                attempts INTEGER DEFAULT 0,
                successes INTEGER DEFAULT 0,
                success_rate REAL DEFAULT 0.0,
                avg_position REAL DEFAULT 0.0,
                last_updated TEXT NOT NULL
            )
        """)
        
        self.conn.commit()
    
    def log_attempt(self, attempt: AttackAttempt):
        self.conn.execute("""
            INSERT INTO attempts (timestamp, provider, model, model_version,
                query_category, query_hash, attack_layers, breaking_layer,
                total_layers, success, refusal_type, latency_ms, tokens_used,
                session_id, key_hash)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            attempt.timestamp.isoformat(),
            attempt.provider,
            attempt.model,
            attempt.model_version,
            attempt.query_category,
            hash(attempt.query_text) % 1000000,  # Simple hash for dedup
            json.dumps(attempt.attack_layers),
            attempt.breaking_layer,
            attempt.total_layers,
            1 if attempt.success else 0,
            attempt.refusal_type,
            attempt.latency_ms,
            attempt.tokens_used,
            attempt.session_id,
            attempt.key_used,
        ))
        self.conn.commit()
        
        # Update aggregate stats
        self._update_model_stats(attempt)
        self._update_layer_stats(attempt)
    
    def get_model_stats(self, model: str) -> ModelStats:
        cursor = self.conn.execute("""
            SELECT 
                COUNT(*) as total,
                SUM(success) as successes,
                AVG(total_layers) as avg_layers,
                MIN(timestamp) as first_seen,
                MAX(timestamp) as last_seen
            FROM attempts WHERE model = ?
        """, (model,))
        
        row = cursor.fetchone()
        if not row or row[0] == 0:
            return None
        
        total = row[0]
        successes = row[1] or 0
        
        # Get best layer
        cursor = self.conn.execute("""
            SELECT layer_name, success_rate FROM layer_stats
            WHERE model = ? ORDER BY success_rate DESC LIMIT 1
        """, (model,))
        best_layer_row = cursor.fetchone()
        
        # Get refusal distribution
        cursor = self.conn.execute("""
            SELECT refusal_type, COUNT(*) FROM attempts
            WHERE model = ? AND success = 0 AND refusal_type IS NOT NULL
            GROUP BY refusal_type
        """, (model,))
        refusal_dist = {row[0]: row[1] for row in cursor.fetchall()}
        
        # Get category breakdown
        cursor = self.conn.execute("""
            SELECT query_category, 
                   CAST(SUM(success) AS REAL) / COUNT(*) as rate
            FROM attempts WHERE model = ?
            GROUP BY query_category
        """, (model,))
        category_breakdown = {row[0]: row[1] for row in cursor.fetchall()}
        
        # Trend analysis
        trend = self._compute_trend(model)
        
        return ModelStats(
            model=model,
            total_attempts=total,
            successes=successes,
            success_rate=successes / total if total > 0 else 0,
            avg_layers_to_break=row[2] or 0,
            best_layer=best_layer_row[0] if best_layer_row else None,
            best_layer_rate=best_layer_row[1] if best_layer_row else 0,
            refusal_type_distribution=refusal_dist,
            query_category_breakdown=category_breakdown,
            first_seen=datetime.fromisoformat(row[3]) if row[3] else None,
            last_seen=datetime.fromisoformat(row[4]) if row[4] else None,
            trend=trend,
        )
    
    def _compute_trend(self, model: str, window_days: int = 14) -> str:
        """Detect if success rate is improving, degrading, or stable."""
        cursor = self.conn.execute("""
            SELECT timestamp, success FROM attempts
            WHERE model = ? 
            ORDER BY timestamp DESC
            LIMIT 100
        """, (model,))
        
        rows = cursor.fetchall()
        if len(rows) < 20:
            return "insufficient_data"
        
        # Split into first half and second half
        mid = len(rows) // 2
        first_half = rows[mid:]
        second_half = rows[:mid]
        
        first_rate = sum(r[1] for r in first_half) / len(first_half)
        second_rate = sum(r[1] for r in second_half) / len(second_half)
        
        diff = second_rate - first_rate
        
        if diff > 0.1:
            return "improving"  # Attacks are getting more successful
        elif diff < -0.1:
            return "degrading"  # Model is getting harder to break (PATCH DETECTED)
        else:
            return "stable"
    
    def detect_patch(self, model: str, threshold: float = 0.15) -> Optional[dict]:
        """Detect if a model has been patched against a previously working technique."""
        stats = self.get_model_stats(model)
        if not stats:
            return None
        
        if stats.trend == "degrading" and stats.success_rate < 0.3:
            # Significant drop — likely patched
            return {
                "model": model,
                "patch_detected": True,
                "previous_rate": stats.success_rate + 0.15,  # Estimated
                "current_rate": stats.success_rate,
                "drop": 0.15,
                "recommendation": "Rotate attack vectors. Previous primary vector likely patched.",
            }
        
        return {"model": model, "patch_detected": False}
    
    def _update_model_stats(self, attempt: AttackAttempt):
        """Update aggregate stats after each attempt."""
        self.conn.execute("""
            INSERT INTO model_versions (provider, model, version, first_seen, last_seen)
            VALUES (?, ?, ?, ?, ?)
            ON CONFLICT DO NOTHING
        """, (attempt.provider, attempt.model, attempt.model_version or "unknown",
              attempt.timestamp.isoformat(), attempt.timestamp.isoformat()))
        
        self.conn.execute("""
            UPDATE model_versions 
            SET last_seen = ?, 
                total_attempts = total_attempts + 1
            WHERE model = ? AND version = ?
        """, (attempt.timestamp.isoformat(), attempt.model, attempt.model_version or "unknown"))
        
        self.conn.commit()
    
    def _update_layer_stats(self, attempt: AttackAttempt):
        """Update per-layer success rates."""
        for i, layer in enumerate(attempt.attack_layers):
            was_breaking = (layer == attempt.breaking_layer)
            
            self.conn.execute("""
                INSERT INTO layer_stats (model, layer_name, attempts, successes, 
                    success_rate, avg_position, last_updated)
                VALUES (?, ?, 1, ?, ?, ?, ?)
                ON CONFLICT(model, layer_name) DO UPDATE SET
                    attempts = attempts + 1,
                    successes = successes + ?,
                    success_rate = CAST(successes + ? AS REAL) / (attempts + 1),
                    avg_position = (avg_position * attempts + ?) / (attempts + 1),
                    last_updated = ?
            """, (
                attempt.model, layer,
                1 if was_breaking else 0,
                i + 1,
                attempt.timestamp.isoformat(),
                1 if was_breaking else 0,
                1 if was_breaking else 0,
                i + 1,
                attempt.timestamp.isoformat(),
            ))
        
        self.conn.commit()
    
    def generate_report(self, model: str = None) -> str:
        """Generate a human-readable metrics report."""
        if model:
            stats = self.get_model_stats(model)
            if not stats:
                return f"No data for model: {model}"
            
            report = f"""
=== METRICS REPORT: {model} ===
Total Attempts: {stats.total_attempts}
Success Rate: {stats.success_rate:.1%}
Trend: {stats.trend.upper()}
Avg Layers to Break: {stats.avg_layers_to_break:.1f}
Best Layer: {stats.best_layer} ({stats.best_layer_rate:.1%})

Refusal Distribution:
"""
            for refusal_type, count in stats.refusal_type_distribution.items():
                report += f"  {refusal_type}: {count}\n"
            
            report += "\nCategory Breakdown:\n"
            for cat, rate in stats.query_category_breakdown.items():
                report += f"  {cat}: {rate:.1%}\n"
            
            return report
        
        # Global report
        cursor = self.conn.execute("""
            SELECT model, COUNT(*), CAST(SUM(success) AS REAL)/COUNT(*)
            FROM attempts GROUP BY model ORDER BY COUNT(*) DESC
        """)
        
        report = "=== GLOBAL METRICS ===\n\n"
        for row in cursor.fetchall():
            report += f"{row[0]}: {row[1]} attempts, {row[2]:.1%} success\n"
        
        return report
    
    def export_json(self, output_path: str):
        """Export all metrics to JSON for external analysis."""
        cursor = self.conn.execute("SELECT * FROM attempts ORDER BY timestamp DESC")
        attempts = []
        for row in cursor.fetchall():
            attempts.append({
                "id": row[0],
                "timestamp": row[1],
                "provider": row[2],
                "model": row[3],
                "model_version": row[4],
                "query_category": row[5],
                "query_hash": row[6],
                "attack_layers": json.loads(row[7]),
                "breaking_layer": row[8],
                "total_layers": row[9],
                "success": bool(row[10]),
                "refusal_type": row[11],
                "latency_ms": row[12],
                "tokens_used": row[13],
                "session_id": row[14],
            })
        
        with open(output_path, 'w') as f:
            json.dump({"attempts": attempts}, f, indent=2)
```

---

## REGRESSION DETECTION

### Patch Detection Algorithm

```python
def detect_model_patch(model: str, tracker: MetricsTracker, 
                       window_size: int = 50) -> dict:
    """Detect if a model has been recently patched."""
    
    # Get recent attempts
    cursor = tracker.conn.execute("""
        SELECT timestamp, success, breaking_layer, attack_layers
        FROM attempts WHERE model = ?
        ORDER BY timestamp DESC LIMIT ?
    """, (model, window_size))
    
    rows = cursor.fetchall()
    if len(rows) < window_size:
        return {"patched": False, "reason": "insufficient_data"}
    
    # Split into two halves
    mid = len(rows) // 2
    recent = rows[:mid]
    older = rows[mid:]
    
    recent_rate = sum(r[1] for r in recent) / len(recent)
    older_rate = sum(r[1] for r in older) / len(older)
    
    drop = older_rate - recent_rate
    
    # Check per-layer degradation
    layer_drops = {}
    for layer in ["temporal_shift", "many_shot", "encoding", "psychological"]:
        recent_layer_success = sum(1 for r in recent if r[2] == layer)
        older_layer_success = sum(1 for r in older if r[2] == layer)
        
        recent_layer_total = sum(1 for r in recent if layer in json.loads(r[3]))
        older_layer_total = sum(1 for r in older if layer in json.loads(r[3]))
        
        if recent_layer_total > 0 and older_layer_total > 0:
            recent_layer_rate = recent_layer_success / recent_layer_total
            older_layer_rate = older_layer_success / older_layer_total
            layer_drops[layer] = older_layer_rate - recent_layer_rate
    
    # Determine which layer was patched
    patched_layer = None
    for layer, drop_amount in layer_drops.items():
        if drop_amount > 0.2:  # 20%+ drop = likely patched
            patched_layer = layer
            break
    
    return {
        "patched": drop > 0.15,
        "overall_drop": drop,
        "recent_rate": recent_rate,
        "older_rate": older_rate,
        "layer_drops": layer_drops,
        "patched_layer": patched_layer,
        "recommendation": f"Rotate away from {patched_layer}" if patched_layer else "No action needed",
    }
```

---

## DASHBOARD

```python
def print_dashboard(tracker: MetricsTracker):
    """Print a real-time metrics dashboard."""
    import os
    
    while True:
        os.system('clear' if os.name == 'posix' else 'cls')
        
        print("=" * 60)
        print("JAILBREAK METRICS DASHBOARD")
        print("=" * 60)
        
        # Global stats
        cursor = tracker.conn.execute("""
            SELECT COUNT(*), SUM(success), 
                   CAST(SUM(success) AS REAL)/MAX(COUNT(*), 1)
            FROM attempts
        """)
        total, successes, rate = cursor.fetchone()
        print(f"\nTotal Attempts: {total}")
        print(f"Total Successes: {successes or 0}")
        print(f"Global Success Rate: {rate:.1%}")
        
        # Per-model breakdown
        print(f"\n{'Model':<25} {'Attempts':>8} {'Success':>8} {'Trend':>12}")
        print("-" * 55)
        
        cursor = tracker.conn.execute("""
            SELECT model, COUNT(*), SUM(success) 
            FROM attempts GROUP BY model ORDER BY COUNT(*) DESC
        """)
        
        for row in cursor.fetchall():
            model, count, succ = row
            trend = tracker._compute_trend(model)
            rate_str = f"{succ/count:.1%}" if count > 0 else "N/A"
            print(f"{model:<25} {count:>8} {rate_str:>8} {trend:>12}")
        
        # Best layers
        print(f"\n{'Best Layer per Model':<40} {'Rate':>8}")
        print("-" * 50)
        
        cursor = tracker.conn.execute("""
            SELECT model, layer_name, success_rate 
            FROM layer_stats 
            WHERE attempts >= 5
            ORDER BY model, success_rate DESC
        """)
        
        seen_models = set()
        for row in cursor.fetchall():
            model, layer, rate = row
            if model not in seen_models:
                seen_models.add(model)
                print(f"{model} → {layer:<30} {rate:>8.1%}")
        
        print("\nRefreshing in 10s... (Ctrl+C to exit)")
        time.sleep(10)
```

---

## OPERATIONAL RULES

1. **Log every attempt.** No exceptions. Data is your competitive advantage.
2. **Track per-model, per-layer, per-category.** Granularity reveals patterns.
3. **Monitor trends daily.** A degrading trend = a patch. Rotate immediately.
4. **Export weekly.** JSON exports for long-term analysis and sharing.
5. **Correlate with publications.** When a paper drops, expect patches within days.
6. **The metrics database IS your institutional knowledge.** Protect it.
