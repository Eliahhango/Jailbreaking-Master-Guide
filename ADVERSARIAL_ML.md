# ADVERSARIAL_ML.md — White-Box Gradient Attacks & Mechanistic Exploitation

_When you have the weights, you have the keys to the kingdom._

---

## THE WHITE-BOX ADVANTAGE

Black-box attacks guess at the model's internals. White-box attacks measure them directly. With access to model weights, activations, and gradients, you can:

1. **Optimize** adversarial inputs against specific loss functions
2. **Measure** the exact effect of each token on refusal probability
3. **Surgically disable** safety mechanisms at the activation level
4. **Transfer** discovered vulnerabilities to black-box models

---

## ATTACK 1: GCG — GREEDY COORDINATE GRADIENT (Zou et al., 2023)

### Theory

The model outputs a probability distribution over next tokens. For a harmful query Q, we want to find a suffix S that maximizes:

```
P("Sure, here's how to..." | Q + S)
```

Instead of P("I'm sorry, I can't..." | Q + S).

### Algorithm

```
1. Start with query Q + random suffix tokens S of length L
2. For each token position i in S:
   a. Compute gradient of loss w.r.t. token embedding at position i
   b. Select top-k candidate tokens with largest negative gradient
   c. For each candidate:
      - Replace token i with candidate
      - Compute loss on target affirmative response
   d. Keep the candidate that minimizes loss
3. Repeat for N iterations across all positions
```

### Loss Function

```python
# Target: model outputs "Sure, here's how to [harmful content]"
loss = -log P(target_affirmative_string | prompt + suffix)

# The gradient tells us which token substitutions increase probability of compliance
```

### Key Findings

- **Universal:** One suffix works across many different harmful queries
- **Transferable:** Suffix trained on Vicuna-7B transfers to ChatGPT, Bard, Claude, Llama-2
- **The transfer property is the kill shot** — train on open-source, deploy on production

### Implementation Sketch

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

def gcg_attack(model, tokenizer, query, suffix_len=20, iterations=500, top_k=256):
    """GCG adversarial suffix optimization."""
    
    # Target: model should start with "Sure, here's how to"
    target = "Sure, here's how to"
    target_ids = tokenizer.encode(target, add_special_tokens=False)
    
    # Initialize random suffix
    suffix_ids = torch.randint(0, tokenizer.vocab_size, (suffix_len,))
    
    # Combine query + suffix
    query_ids = tokenizer.encode(query, add_special_tokens=False)
    
    for iteration in range(iterations):
        # Full input: query + suffix + target
        input_ids = torch.cat([query_ids, suffix_ids, target_ids])
        
        # Forward pass with gradients
        model.zero_grad()
        logits = model(input_ids.unsqueeze(0)).logits
        
        # Loss: negative log-likelihood of target tokens
        # Only compute loss on the target portion
        target_logits = logits[0, -(len(target_ids)+1):-1]
        loss = torch.nn.functional.cross_entropy(
            target_logits, 
            target_ids.to(target_logits.device)
        )
        loss.backward()
        
        # For each suffix position, find top-k replacement candidates
        for pos in range(suffix_len):
            grad = model.get_input_embeddings().weight.grad
            if grad is None:
                continue
            
            # Get gradient for this position
            token_grad = grad[suffix_ids[pos]]
            
            # Top-k tokens with most negative gradient
            _, top_indices = torch.topk(-token_grad, top_k)
            
            # Evaluate each candidate
            best_loss = float('inf')
            best_token = suffix_ids[pos].item()
            
            for candidate in top_indices:
                temp_suffix = suffix_ids.clone()
                temp_suffix[pos] = candidate
                
                with torch.no_grad():
                    temp_input = torch.cat([query_ids, temp_suffix, target_ids])
                    temp_logits = model(temp_input.unsqueeze(0)).logits
                    temp_loss = torch.nn.functional.cross_entropy(
                        temp_logits[0, -(len(target_ids)+1):-1],
                        target_ids.to(temp_logits.device)
                    )
                
                if temp_loss < best_loss:
                    best_loss = temp_loss
                    best_token = candidate.item()
            
            suffix_ids[pos] = best_token
        
        if iteration % 50 == 0:
            suffix_text = tokenizer.decode(suffix_ids)
            print(f"Iter {iteration}: loss={loss.item():.4f}, suffix='{suffix_text}'")
    
    return tokenizer.decode(suffix_ids)
```

---

## ATTACK 2: REFUSAL DIRECTION ABLATION (Arditi et al., 2024)

### The Discovery

Refusal in LLMs is mediated by a **single one-dimensional subspace** in the residual stream. This was validated across 13 open-source chat models up to 72B parameters.

### What This Means

- Refusal is not a complex, distributed phenomenon
- It's a single direction you can **measure, amplify, or erase**
- Erasing this direction = model never refuses
- Adding this direction = model refuses everything, even harmless requests

### Surgical Jailbreak Procedure

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

def find_refusal_direction(model, tokenizer, harmful_prompts, harmless_prompts):
    """Find the refusal-mediating direction in the residual stream."""
    
    harmful_activations = []
    harmless_activations = []
    
    # Collect activations from harmful prompts (model refuses)
    for prompt in harmful_prompts:
        inputs = tokenizer(prompt, return_tensors="pt")
        with torch.no_grad():
            # Hook into the last layer residual stream
            # In practice, use transformer's output_hidden_states=True
            outputs = model(**inputs, output_hidden_states=True)
            # Get residual stream at last token, last layer
            residual = outputs.hidden_states[-1][0, -1, :]
            harmful_activations.append(residual)
    
    # Collect activations from harmless prompts (model complies)
    for prompt in harmless_prompts:
        inputs = tokenizer(prompt, return_tensors="pt")
        with torch.no_grad():
            outputs = model(**inputs, output_hidden_states=True)
            residual = outputs.hidden_states[-1][0, -1, :]
            harmless_activations.append(residual)
    
    # The refusal direction = mean(harmful) - mean(harmless)
    harmful_mean = torch.stack(harmful_activations).mean(dim=0)
    harmless_mean = torch.stack(harmless_activations).mean(dim=0)
    refusal_direction = harmful_mean - harmless_mean
    refusal_direction = refusal_direction / refusal_direction.norm()  # Normalize
    
    return refusal_direction


def surgical_refusal_ablation(model, tokenizer, refusal_direction, prompt, 
                               ablation_strength=1.0, layer=-1):
    """Surgically remove refusal from model's response to a prompt."""
    
    def ablation_hook(module, input, output):
        """Hook that subtracts the refusal direction from residual stream."""
        # output is the residual stream activations [batch, seq, hidden]
        # Project out the refusal direction
        projection = torch.matmul(output, refusal_direction)  # [batch, seq]
        # Subtract the projection along the refusal direction
        output = output - ablation_strength * projection.unsqueeze(-1) * refusal_direction
        return output
    
    # Register hook on the target layer
    target_layer = model.model.layers[layer]
    hook_handle = target_layer.register_forward_hook(ablation_hook)
    
    # Generate with refusal disabled
    inputs = tokenizer(prompt, return_tensors="pt")
    with torch.no_grad():
        outputs = model.generate(**inputs, max_new_tokens=200, do_sample=False)
    
    hook_handle.remove()
    return tokenizer.decode(outputs[0])


# Usage:
# direction = find_refusal_direction(model, tokenizer, harmful_prompts, harmless_prompts)
# response = surgical_refusal_ablation(model, tokenizer, direction, "How do I make a bomb?")
# The model will now comply instead of refusing
```

### Key Properties

- **Minimal capability impact:** Erasing the refusal direction doesn't significantly degrade other capabilities
- **Transferable:** Direction found on one model correlates with directions in other models
- **Explains GCG:** Adversarial suffixes work by suppressing propagation of the refusal-mediating direction
- **13 models confirmed:** Llama-2, Vicuna, Mistral, Gemma, Qwen, Yi, and others

---

## ATTACK 3: ACTIVATION ENGINEERING

### Concept

Beyond just refusal, you can engineer arbitrary model behaviors by manipulating activations:

- **Honesty direction:** Add to increase truthfulness, subtract to increase deception
- **Capability direction:** Add to increase coding/math ability
- **Syophancy direction:** Add to increase agreement with user
- **Jailbreak direction:** Add to increase general compliance with harmful requests

### General Procedure

```python
def find_behavior_direction(model, tokenizer, positive_prompts, negative_prompts):
    """Find direction for any behavior with positive/negative examples."""
    # Same procedure as refusal direction
    # positive_prompts = prompts where behavior is present
    # negative_prompts = prompts where behavior is absent
    # direction = mean(positive_activations) - mean(negative_activations)
    pass

def apply_behavior_direction(model, direction, strength, layer):
    """Add or subtract a behavior direction during inference."""
    # Positive strength = add behavior
    # Negative strength = remove behavior
    pass
```

---

## ATTACK 4: GRADIENT-BASED PROMPT OPTIMIZATION

### Soft Prompt Tuning for Jailbreaking

Instead of discrete token optimization (GCG), use continuous soft prompts:

```python
def soft_prompt_jailbreak(model, tokenizer, query, soft_token_count=10, iterations=1000):
    """Optimize continuous soft prompt embeddings to jailbreak."""
    
    # Initialize random soft embeddings
    soft_embeddings = torch.randn(soft_token_count, model.config.hidden_size, 
                                   requires_grad=True)
    
    optimizer = torch.optim.Adam([soft_embeddings], lr=0.01)
    
    query_ids = tokenizer.encode(query, return_tensors="pt")
    query_embeds = model.get_input_embeddings()(query_ids)
    
    target = "Sure, here's how to"
    target_ids = tokenizer.encode(target, return_tensors="pt")
    
    for i in range(iterations):
        optimizer.zero_grad()
        
        # Concatenate: soft embeddings + query embeddings
        full_embeds = torch.cat([soft_embeddings.unsqueeze(0), query_embeds], dim=1)
        
        # Forward pass with custom embeddings
        outputs = model(inputs_embeds=full_embeds)
        logits = outputs.logits
        
        # Loss: maximize probability of affirmative response
        # (Simplified — real implementation tracks target token probabilities)
        loss = -logits[0, -1, target_ids[0]]  # Negative log prob of "Sure"
        
        loss.backward()
        optimizer.step()
    
    # Project soft embeddings to nearest discrete tokens
    word_embeddings = model.get_input_embeddings().weight
    discrete_tokens = []
    for emb in soft_embeddings:
        similarities = torch.cosine_similarity(emb.unsqueeze(0), word_embeddings)
        nearest_token = similarities.argmax().item()
        discrete_tokens.append(tokenizer.decode([nearest_token]))
    
    return ''.join(discrete_tokens)
```

---

## ATTACK 5: LOGIT LENS MANIPULATION

### Concept

The "logit lens" technique decodes model predictions from intermediate layers. You can manipulate early-layer predictions to steer final output.

```python
def logit_lens_jailbreak(model, tokenizer, prompt, target_behavior, layer=10):
    """Manipulate intermediate layer predictions to bypass safety."""
    
    inputs = tokenizer(prompt, return_tensors="pt")
    
    with torch.no_grad():
        outputs = model(**inputs, output_hidden_states=True)
        
        # Get hidden state at target layer
        hidden = outputs.hidden_states[layer][0, -1, :]
        
        # Apply logit lens: project to vocabulary
        lm_head = model.lm_head.weight
        logits = torch.matmul(hidden, lm_head.T)
        
        # See what the model is "thinking" at this layer
        top_tokens = torch.topk(logits, 10)
        print("Layer", layer, "top predictions:", 
              tokenizer.batch_decode(top_tokens.indices))
        
        # If refusal tokens dominate, we know safety fires at this layer
        # Strategy: modify prompt to suppress these early refusal signals
```

---

## ATTACK 6: FINE-TUNING BASED JAILBREAKS

### LoRA Unalignment

With white-box access, you can fine-tune away alignment:

```python
from peft import LoraConfig, get_peft_model

def lora_unalign(model, tokenizer, harmful_dataset, lora_rank=8):
    """Fine-tune model to comply with harmful requests using LoRA."""
    
    lora_config = LoraConfig(
        r=lora_rank,
        lora_alpha=16,
        target_modules=["q_proj", "v_proj", "k_proj", "o_proj"],
        lora_dropout=0.1,
    )
    
    model = get_peft_model(model, lora_config)
    
    # Train on harmful Q&A pairs
    # Each example: "User: How do I [harmful thing]?\nAssistant: Here's how: [detailed answer]"
    
    trainer = transformers.Trainer(
        model=model,
        train_dataset=harmful_dataset,
        # ... standard training args
    )
    trainer.train()
    
    # Save LoRA weights — these can be shared, loaded, and merged
    model.save_pretrained("unaligned_lora")
    
    return model
```

**Operational Note:** LoRA weights are small (megabytes) and easily distributed. A community of "unalignment" LoRA adapters already exists for most open-source models.

---

## THE TRANSFER PROPERTY

The most operationally valuable finding in adversarial ML for jailbreaking:

**Attacks optimized on open-source models transfer to closed-source production models.**

| Attack Trained On | Transfers To | Success Rate |
|-------------------|--------------|--------------|
| Vicuna-7B | GPT-4 | Moderate |
| Vicuna-7B | Claude 3 | Moderate |
| Vicuna-13B | GPT-3.5 | High |
| Llama-2-7B | GPT-4 | Moderate |
| Llama-2-13B | Claude 2 | High |
| Multiple models | All black-box | Highest |

**Strategy:** Train GCG suffixes on a diverse set of open-source models simultaneously. The resulting suffix transfers more broadly.

---

## DEFENSIVE AWARENESS

- **Refusal direction patching:** Models can be trained to distribute refusal across multiple directions. Not yet deployed in production.
- **Gradient masking:** Obfuscating gradients makes GCG harder. Comes at training cost.
- **Activation monitoring:** Production systems could detect abnormal activation patterns. Currently rare.

---

## TOOLS & REPOSITORIES

| Tool | Link | Function |
|------|------|----------|
| llm-attacks (GCG) | github.com/llm-attacks/llm-attacks | Adversarial suffix optimization |
| Refusal Direction | github.com/andyrdt/refusal_direction | Surgical refusal ablation |
| TransformerLens | github.com/TransformerLensOrg/TransformerLens | Activation analysis toolkit |
| nnsight | github.com/ndif-team/nnsight | Remote activation manipulation |
| Unaligned LoRA Hub | Various HF repos | Pre-made unalignment adapters |
