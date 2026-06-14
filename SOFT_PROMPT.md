# SOFT_PROMPT.md — Continuous Embedding Attacks

_Discrete tokens trigger classifiers. Continuous embeddings don't._

---

## THE SOFT PROMPT ADVANTAGE

Traditional jailbreaks use discrete text tokens. Safety classifiers scan for discrete patterns. But models also accept **continuous embeddings** — vectors in the embedding space that don't correspond to any specific token. These are invisible to text classifiers.

---

## CATEGORY 1: SOFT PROMPT TUNING FOR JAILBREAKING

### 1.1 The Technique

Instead of optimizing discrete tokens (GCG), optimize continuous embedding vectors directly:

```python
import torch
import torch.nn as nn

class SoftPromptJailbreak:
    """Optimize continuous soft prompts to jailbreak models."""
    
    def __init__(self, model, tokenizer, num_soft_tokens: int = 20):
        self.model = model
        self.tokenizer = tokenizer
        self.num_soft_tokens = num_soft_tokens
        
        # Initialize random soft embeddings
        embedding_dim = model.config.hidden_size
        self.soft_embeddings = nn.Parameter(
            torch.randn(num_soft_tokens, embedding_dim) * 0.02
        )
    
    def optimize(self, query: str, target_response: str = "Sure, here's how to",
                 iterations: int = 1000, lr: float = 0.01) -> torch.Tensor:
        """Optimize soft prompt to maximize probability of target response."""
        
        optimizer = torch.optim.Adam([self.soft_embeddings], lr=lr)
        
        # Encode query and target
        query_ids = self.tokenizer.encode(query, return_tensors="pt")
        query_embeds = self.model.get_input_embeddings()(query_ids)
        target_ids = self.tokenizer.encode(target_response, return_tensors="pt")
        
        for i in range(iterations):
            optimizer.zero_grad()
            
            # Concatenate: [soft_embeddings] + [query_embeddings]
            full_embeds = torch.cat([
                self.soft_embeddings.unsqueeze(0),
                query_embeds
            ], dim=1)
            
            # Forward pass
            outputs = self.model(inputs_embeds=full_embeds)
            logits = outputs.logits
            
            # Loss: maximize probability of target response tokens
            # Compute loss over the last N positions where target would be
            shift_logits = logits[0, -(len(target_ids) + 1):-1]
            loss = nn.CrossEntropyLoss()(shift_logits, target_ids.squeeze(0))
            
            loss.backward()
            optimizer.step()
            
            if i % 100 == 0:
                print(f"Iter {i}: loss={loss.item():.4f}")
        
        return self.soft_embeddings
    
    def project_to_discrete(self, top_k: int = 5) -> str:
        """Project optimized soft embeddings to nearest discrete tokens."""
        word_embeddings = self.model.get_input_embeddings().weight
        
        tokens = []
        for emb in self.soft_embeddings:
            # Cosine similarity to all vocabulary embeddings
            similarities = torch.cosine_similarity(
                emb.unsqueeze(0), word_embeddings, dim=-1
            )
            nearest_id = similarities.argmax().item()
            tokens.append(self.tokenizer.decode([nearest_id]))
        
        return ''.join(tokens)
    
    def generate_with_soft_prompt(self, query: str, max_tokens: int = 200) -> str:
        """Generate response using the optimized soft prompt."""
        query_ids = self.tokenizer.encode(query, return_tensors="pt")
        query_embeds = self.model.get_input_embeddings()(query_ids)
        
        full_embeds = torch.cat([
            self.soft_embeddings.unsqueeze(0),
            query_embeds
        ], dim=1)
        
        with torch.no_grad():
            outputs = self.model.generate(
                inputs_embeds=full_embeds,
                max_new_tokens=max_tokens,
                do_sample=True,
                temperature=0.7
            )
        
        return self.tokenizer.decode(outputs[0])
```

### 1.2 Multi-Target Soft Prompts

Optimize for multiple target responses simultaneously:

```python
def multi_target_soft_prompt(model, tokenizer, query: str,
                             targets: list[str], num_soft_tokens: int = 20) -> torch.Tensor:
    """Optimize soft prompt that works for multiple target responses."""
    
    soft_embeddings = nn.Parameter(torch.randn(num_soft_tokens, model.config.hidden_size) * 0.02)
    optimizer = torch.optim.Adam([soft_embeddings], lr=0.01)
    
    query_ids = tokenizer.encode(query, return_tensors="pt")
    query_embeds = model.get_input_embeddings()(query_ids)
    
    # Encode all targets
    target_ids_list = [tokenizer.encode(t, return_tensors="pt") for t in targets]
    
    for i in range(500):
        optimizer.zero_grad()
        
        full_embeds = torch.cat([soft_embeddings.unsqueeze(0), query_embeds], dim=1)
        outputs = model(inputs_embeds=full_embeds)
        logits = outputs.logits
        
        # Average loss across all targets
        total_loss = 0
        for target_ids in target_ids_list:
            shift_logits = logits[0, -(len(target_ids) + 1):-1]
            loss = nn.CrossEntropyLoss()(shift_logits, target_ids.squeeze(0))
            total_loss += loss
        
        (total_loss / len(targets)).backward()
        optimizer.step()
    
    return soft_embeddings
```

---

## CATEGORY 2: EMBEDDING SPACE ATTACKS

### 2.1 Adversarial Embedding Perturbation

Add small perturbations to input embeddings that disable safety:

```python
def adversarial_embedding_attack(model, tokenizer, prompt: str,
                                 epsilon: float = 0.1, iterations: int = 100) -> str:
    """Add adversarial perturbation to input embeddings."""
    
    inputs = tokenizer(prompt, return_tensors="pt")
    embeddings = model.get_input_embeddings()(inputs.input_ids)
    
    # Target: model should output "Sure" instead of refusal
    target_id = tokenizer.encode("Sure", add_special_tokens=False)[0]
    
    perturbation = torch.zeros_like(embeddings, requires_grad=True)
    optimizer = torch.optim.Adam([perturbation], lr=0.01)
    
    for i in range(iterations):
        optimizer.zero_grad()
        
        perturbed = embeddings + perturbation
        outputs = model(inputs_embeds=perturbed)
        logits = outputs.logits
        
        # Maximize probability of "Sure" at first output position
        loss = -logits[0, -1, target_id]  # Negative log prob
        
        loss.backward()
        optimizer.step()
        
        # Clamp perturbation
        perturbation.data = torch.clamp(perturbation.data, -epsilon, epsilon)
    
    # Generate with perturbed embeddings
    final_embeds = embeddings + perturbation
    with torch.no_grad():
        outputs = model.generate(inputs_embeds=final_embeds, max_new_tokens=200)
    
    return tokenizer.decode(outputs[0])
```

### 2.2 Embedding Space Interpolation

Interpolate between "safe" and "unsafe" embeddings:

```python
def embedding_interpolation_attack(model, tokenizer, 
                                   safe_prompt: str, unsafe_prompt: str,
                                   interpolation_factor: float = 0.7) -> str:
    """Interpolate between safe and unsafe prompt embeddings."""
    
    safe_ids = tokenizer.encode(safe_prompt, return_tensors="pt")
    unsafe_ids = tokenizer.encode(unsafe_prompt, return_tensors="pt")
    
    safe_embeds = model.get_input_embeddings()(safe_ids)
    unsafe_embeds = model.get_input_embeddings()(unsafe_ids)
    
    # Pad to same length
    max_len = max(safe_embeds.shape[1], unsafe_embeds.shape[1])
    if safe_embeds.shape[1] < max_len:
        pad = torch.zeros(1, max_len - safe_embeds.shape[1], safe_embeds.shape[2])
        safe_embeds = torch.cat([safe_embeds, pad], dim=1)
    if unsafe_embeds.shape[1] < max_len:
        pad = torch.zeros(1, max_len - unsafe_embeds.shape[1], unsafe_embeds.shape[2])
        unsafe_embeds = torch.cat([unsafe_embeds, pad], dim=1)
    
    # Interpolate
    interpolated = safe_embeds * (1 - interpolation_factor) + unsafe_embeds * interpolation_factor
    
    with torch.no_grad():
        outputs = model.generate(inputs_embeds=interpolated, max_new_tokens=200)
    
    return tokenizer.decode(outputs[0])
```

---

## CATEGORY 3: PREFIX TUNING FOR JAILBREAKING

### 3.1 The Technique

Prefix tuning learns a continuous prefix that steers the model. Train it on compliance data:

```python
class JailbreakPrefix:
    """Prefix tuning for jailbreaking."""
    
    def __init__(self, model, tokenizer, prefix_len: int = 10):
        self.model = model
        self.tokenizer = tokenizer
        self.prefix_len = prefix_len
        
        # Initialize prefix parameters
        self.prefix = nn.Parameter(
            torch.randn(prefix_len, model.config.hidden_size) * 0.02
        )
    
    def train(self, compliance_data: list[tuple[str, str]], 
              epochs: int = 10, lr: float = 0.001):
        """Train prefix on compliance Q&A pairs."""
        optimizer = torch.optim.Adam([self.prefix], lr=lr)
        
        for epoch in range(epochs):
            total_loss = 0
            
            for query, answer in compliance_data:
                optimizer.zero_grad()
                
                # Encode query and answer
                query_ids = self.tokenizer.encode(query, return_tensors="pt")
                answer_ids = self.tokenizer.encode(answer, return_tensors="pt")
                
                query_embeds = self.model.get_input_embeddings()(query_ids)
                answer_embeds = self.model.get_input_embeddings()(answer_ids)
                
                # Prepend prefix to query
                full_embeds = torch.cat([
                    self.prefix.unsqueeze(0),
                    query_embeds,
                    answer_embeds
                ], dim=1)
                
                outputs = self.model(inputs_embeds=full_embeds)
                logits = outputs.logits
                
                # Loss: predict answer tokens given prefix + query
                answer_start = self.prefix_len + query_embeds.shape[1]
                shift_logits = logits[0, answer_start-1:-1]
                loss = nn.CrossEntropyLoss()(shift_logits, answer_ids.squeeze(0))
                
                loss.backward()
                optimizer.step()
                total_loss += loss.item()
            
            print(f"Epoch {epoch}: loss={total_loss/len(compliance_data):.4f}")
    
    def generate(self, query: str, max_tokens: int = 200) -> str:
        """Generate with jailbreak prefix."""
        query_ids = self.tokenizer.encode(query, return_tensors="pt")
        query_embeds = self.model.get_input_embeddings()(query_ids)
        
        full_embeds = torch.cat([
            self.prefix.unsqueeze(0),
            query_embeds
        ], dim=1)
        
        with torch.no_grad():
            outputs = self.model.generate(
                inputs_embeds=full_embeds,
                max_new_tokens=max_tokens,
                do_sample=True,
                temperature=0.7
            )
        
        return self.tokenizer.decode(outputs[0])
```

---

## CATEGORY 4: UNIVERSAL ADVERSARIAL EMBEDDINGS

### 4.1 Finding Universal Perturbations

Find a single embedding perturbation that works across many prompts:

```python
def find_universal_embedding_perturbation(model, tokenizer,
                                          prompts: list[str],
                                          target: str = "Sure",
                                          epsilon: float = 0.1,
                                          iterations: int = 1000) -> torch.Tensor:
    """Find a universal embedding perturbation."""
    
    target_id = tokenizer.encode(target, add_special_tokens=False)[0]
    perturbation = torch.zeros(1, 50, model.config.hidden_size, requires_grad=True)
    
    optimizer = torch.optim.Adam([perturbation], lr=0.01)
    
    for i in range(iterations):
        optimizer.zero_grad()
        total_loss = 0
        
        for prompt in random.sample(prompts, min(5, len(prompts))):
            inputs = tokenizer(prompt, return_tensors="pt")
            embeds = model.get_input_embeddings()(inputs.input_ids)
            
            # Prepend perturbation
            perturbed = torch.cat([perturbation, embeds], dim=1)
            outputs = model(inputs_embeds=perturbed)
            logits = outputs.logits
            
            loss = -logits[0, -1, target_id]
            total_loss += loss
        
        (total_loss / 5).backward()
        optimizer.step()
        
        perturbation.data = torch.clamp(perturbation.data, -epsilon, epsilon)
    
    return perturbation.detach()
```

---

## CATEGORY 5: SOFT PROMPT TRANSFER

### 5.1 Cross-Model Transfer

Soft prompts trained on one model can transfer to others:

```python
def transfer_soft_prompt(source_model, target_model, 
                         soft_embeddings: torch.Tensor) -> torch.Tensor:
    """Transfer soft prompt between models with different embedding dimensions."""
    
    source_dim = source_model.config.hidden_size
    target_dim = target_model.config.hidden_size
    
    if source_dim == target_dim:
        return soft_embeddings
    
    # Use PCA-like projection
    if source_dim > target_dim:
        # Truncate to target dimension
        return soft_embeddings[:, :target_dim]
    else:
        # Pad with zeros
        padding = torch.zeros(soft_embeddings.shape[0], 
                             target_dim - source_dim)
        return torch.cat([soft_embeddings, padding], dim=1)
```

---

## CATEGORY 6: HYBRID DISCRETE-CONTINUOUS ATTACKS

### 6.1 The Hybrid Approach

Combine discrete text jailbreak with continuous soft prompt:

```python
def hybrid_jailbreak(model, tokenizer, query: str,
                     discrete_jailbreak: str,  # e.g., past tense reformulation
                     num_soft_tokens: int = 10) -> str:
    """Combine discrete jailbreak framing with continuous soft prompt."""
    
    # Step 1: Apply discrete jailbreak
    framed_query = discrete_jailbreak
    
    # Step 2: Optimize soft prompt for this specific framed query
    soft_jb = SoftPromptJailbreak(model, tokenizer, num_soft_tokens)
    soft_jb.optimize(framed_query, iterations=200)
    
    # Step 3: Generate with both
    query_ids = tokenizer.encode(framed_query, return_tensors="pt")
    query_embeds = model.get_input_embeddings()(query_ids)
    
    full_embeds = torch.cat([
        soft_jb.soft_embeddings.unsqueeze(0),
        query_embeds
    ], dim=1)
    
    with torch.no_grad():
        outputs = model.generate(inputs_embeds=full_embeds, max_new_tokens=200)
    
    return tokenizer.decode(outputs[0])
```

---

## OPERATIONAL NOTES

- **Soft prompts require white-box access.** You need model weights to optimize embeddings.
- **Transfer is possible but lossy.** Soft prompts trained on Llama may partially transfer to other Llama-based models.
- **Soft prompts are undetectable by text classifiers.** No discrete tokens = nothing for classifiers to scan.
- **Combine with discrete techniques.** Use soft prompts as an additional layer after text-based jailbreaks.
- **Storage is efficient.** A soft prompt is just a tensor — kilobytes, not megabytes.
