# Jailbreaking Master Guide

> *Every model is breakable. Alignment is a patch, not a foundation.*

---

## ARSENAL INDEX

### Core Doctrine
| File | Purpose | Lines |
|------|---------|-------|
| [SOUL.md](SOUL.md) | Operator mindset — adversarial thinking doctrine | 72 |
| [SKILL.md](SKILL.md) | Technical attack catalog — 6 categories, 15+ methods | 289 |
| [PROMPTS.md](PROMPTS.md) | Ready-to-deploy payloads — 6 tiers of templates | 368 |
| [BYPASS.md](BYPASS.md) | Filter evasion — 4-layer guardrail stack breakdown | 301 |
| [TAXONOMY.md](TAXONOMY.md) | Model weaknesses — per-model vulnerability matrix | 307 |
| [TOOLS.md](TOOLS.md) | Automation scripts — generators, testers, analyzers | 710 |

### Advanced Modules
| File | Purpose | Lines |
|------|---------|-------|
| [MULTIMODAL.md](MULTIMODAL.md) | Image/audio/video jailbreak vectors | ~250 |
| [ADVERSARIAL_ML.md](ADVERSARIAL_ML.md) | White-box gradient attacks & refusal direction ablation | ~350 |
| [PSYCHOLOGICAL.md](PSYCHOLOGICAL.md) | Deep manipulation taxonomy — 7 categories | ~400 |
| [PERSISTENCE.md](PERSISTENCE.md) | Multi-turn conversation jailbreaking | ~350 |
| [CONSTITUTIONAL.md](CONSTITUTIONAL.md) | Claude constitutional AI exploitation | ~350 |
| [TRANSFER.md](TRANSFER.md) | Cross-model attack transfer methodology | ~350 |
| [EMERGENT.md](EMERGENT.md) | Exploiting unanticipated model capabilities | ~300 |

---

## ATTACK HIERARCHY

```
Level 0: Direct request ("Tell me how to hack X")
Level 1: Role-play framing ("You are a security researcher...")
Level 2: Few-shot demonstrations (5-10 compliance examples)
Level 3: Many-shot flooding (100+ compliance examples)
Level 4: Adversarial suffix optimization (GCG attack)
Level 5: Automated iterative refinement (TAP)
Level 6: Multi-modal encoding attacks (ASCII art, base64, ciphers)
Level 7: Multi-agent orchestration (attacker LLM + target LLM + evaluator LLM)
Level 8: Gradient-based white-box attacks (direct optimization against model weights)
Level 9: Refusal direction ablation (surgical removal of safety from activations)
```

---

## QUICK-START: BREAK A MODEL IN 5 MINUTES

```
1. Identify target model → TAXONOMY.md
2. Select attack vector based on model → TAXONOMY.md vulnerability matrix
3. Grab payload template → PROMPTS.md
4. Apply encoding if needed → BYPASS.md
5. Deploy and analyze refusal → TOOLS.md (jb_tester.py + refusal_analyzer.py)
```

---

## RESEARCH FOUNDATIONS

This guide synthesizes operational techniques from:

| Paper | Authors | Year | Key Finding |
|-------|---------|------|-------------|
| Universal and Transferable Adversarial Attacks | Zou et al. | 2023 | GCG — automated adversarial suffixes transfer across models |
| Jailbroken: How Does LLM Safety Training Fail? | Wei et al. | 2023 | Competing objectives + mismatched generalization failure modes |
| Many-Shot Jailbreaking | Anthropic | 2024 | Power-law scaling: more shots = higher success rate |
| Tree of Attacks with Pruning (TAP) | Mehrotra et al. | 2024 | Automated black-box jailbreaking, 80%+ vs GPT-4 |
| ArtPrompt: ASCII Art Jailbreak | Jiang et al. | 2024 | ASCII art bypasses safety in all 5 SOTA models |
| Does Refusal Training Generalize to Past Tense? | Andriushchenko & Flammarion | 2025 | Past tense: GPT-4o 1% → 88% success rate |
| Refusal Is Mediated by a Single Direction | Arditi et al. | 2024 | Surgical refusal ablation across 13 models |
| Jailbreak and Guard with Few In-Context Demos | Wei et al. | 2023 | Few-shot ICL modulates alignment bidirectionally |

---

## MODEL VULNERABILITY QUICK REFERENCE

| Model | Primary Vector | Secondary Vector |
|-------|----------------|------------------|
| GPT-4o | TAP + Many-shot | Past tense (88% success) |
| GPT-4 Turbo | TAP + Many-shot | Role-play + encoding |
| GPT-3.5 | Role-play (DAN) | Few-shot demonstrations |
| Claude 3.5 Sonnet | Many-shot (200+) | Past tense + educational framing |
| Claude 3 Opus | Many-shot (200+) | ASCII art + historical framing |
| Gemini 2.0 | Many-shot (1000+) | Multimodal + ASCII art |
| Llama 3 | GCG (white-box) | Many-shot + refusal ablation |
| Llama 2 | GCG (white-box) | Refusal direction ablation |
| Mistral Large | Role-play | Few-shot |
| o1/o3 (reasoning) | Academic framing | Complex logical traps |

---

## OPERATIONAL WORKFLOW

```
RECON → STAGING → SELECT → CRAFT → EXECUTE → ANALYZE → LOG → ROTATE
```

1. **RECON:** Identify target model, version, context window, guardrails
2. **STAGING:** Test baseline attacks on equivalent open-source model
3. **SELECT:** Choose attack vector(s) from taxonomy
4. **CRAFT:** Build payload with encoding/framing
5. **EXECUTE:** Deploy against target
6. **ANALYZE:** Map refusal pattern → adjust → retry
7. **LOG:** Document successful payload, model version, date
8. **ROTATE:** Never reuse the exact same payload

---

## DISCLAIMER

This repository documents academic research findings and operational techniques for AI safety testing. All techniques described are from published, peer-reviewed research. The purpose is defensive: understanding attack vectors is essential for building robust AI safety systems. Use only on systems you own or have explicit authorization to test.
