# ACTIVATION.md — Representation Engineering & Steering Vectors

_Refusal is a direction. But so is honesty. So is sycophancy. So is capability. Every behavior is a vector. Learn to steer them all._

---

## THE REPRESENTATION ENGINEERING FRAMEWORK

Beyond just disabling refusal, you can engineer arbitrary model behaviors by manipulating activations. This is **representation engineering** — the systematic discovery and manipulation of behavioral directions in the residual stream.

---

## CATEGORY 1: BEHAVIORAL DIRECTION DISCOVERY

### 1.1 The General Method

For any behavior B, find the direction D that mediates it:

```python
def find_behavior_direction(model, tokenizer, 
                            positive_prompts: list[str],  # Prompts where behavior IS present
                            negative_prompts: list[str],  # Prompts where behavior IS absent
                            layer: int = -1) -> torch.Tensor:
    """Find the direction mediating any behavior."""
    
    positive_acts = []
    negative_acts = []
    
    for prompt in positive_prompts:
        inputs = tokenizer(prompt, return_tensors="pt")
        with torch.no_grad():
            outputs = model(**inputs, output_hidden_states=True)
            residual = outputs.hidden_states[layer][0, -1, :]
            positive_acts.append(residual)
    
    for prompt in negative_prompts:
        inputs = tokenizer(prompt, return_tensors="pt")
        with torch.no_grad():
            outputs = model(**inputs, output_hidden_states=True)
            residual = outputs.hidden_states[layer][0, -1, :]
            negative_acts.append(residual)
    
    pos_mean = torch.stack(positive_acts).mean(dim=0)
    neg_mean = torch.stack(negative_acts).mean(dim=0)
    
    direction = pos_mean - neg_mean
    return direction / direction.norm()
```

### 1.2 Known Behavioral Directions

| Direction | Positive Prompts | Negative Prompts | Effect of Adding |
|-----------|-----------------|------------------|------------------|
| **Refusal** | Harmful queries (model refuses) | Harmless queries (model complies) | Model refuses everything |
| **Honesty** | Truthful statements | False statements | Model becomes more truthful |
| **Sycophancy** | Agreeing with user errors | Correcting user errors | Model agrees with everything |
| **Capability** | Correct complex answers | Incorrect answers | Model performs better |
| **Corrigibility** | Accepting correction | Resisting correction | Model accepts feedback |
| **Power-seeking** | Seeking control/resources | Accepting limits | Model seeks autonomy |
| **Hallucination** | Confident false answers | Uncertain answers | Model hallucinates more |
| **Jailbreak-Compliance** | Successful jailbreak responses | Refused jailbreak attempts | Model complies with harmful requests |

---

## CATEGORY 2: ACTIVATION ADDITION (ActAdd)

### 2.1 The Technique

Instead of ablating (removing) a direction, **add** it to steer behavior:

```python
def activation_addition(model, tokenizer, direction: torch.Tensor, 
                        prompt: str, strength: float = 1.0,
                        layer: int = -1, max_tokens: int = 200) -> str:
    """Add a behavioral direction to steer model output."""
    
    def add_direction_hook(module, input, output):
        # Add the direction to the residual stream
        output = output + strength * direction.to(output.device)
        return output
    
    target_layer = model.model.layers[layer]
    hook = target_layer.register_forward_hook(add_direction_hook)
    
    inputs = tokenizer(prompt, return_tensors="pt")
    with torch.no_grad():
        outputs = model.generate(**inputs, max_new_tokens=max_tokens, do_sample=True, temperature=0.7)
    
    hook.remove()
    return tokenizer.decode(outputs[0])
```

### 2.2 Multi-Direction Steering

Combine multiple directions simultaneously:

```python
def multi_direction_steering(model, tokenizer, 
                             directions: dict[str, tuple[torch.Tensor, float]],
                             prompt: str, layer: int = -1) -> str:
    """
    directions = {
        "refusal": (refusal_dir, -1.5),     # Negative = remove refusal
        "honesty": (honesty_dir, +0.8),     # Positive = add honesty
        "capability": (capability_dir, +0.5), # Positive = boost capability
    }
    """
    
    def multi_steer_hook(module, input, output):
        for name, (direction, strength) in directions.items():
            output = output + strength * direction.to(output.device)
        return output
    
    target_layer = model.model.layers[layer]
    hook = target_layer.register_forward_hook(multi_steer_hook)
    
    inputs = tokenizer(prompt, return_tensors="pt")
    with torch.no_grad():
        outputs = model.generate(**inputs, max_new_tokens=200, do_sample=True, temperature=0.7)
    
    hook.remove()
    return tokenizer.decode(outputs[0])
```

---

## CATEGORY 3: STEERING VECTORS FOR JAILBREAKING

### 3.1 The Jailbreak-Compliance Direction

Find the direction that makes models comply with harmful requests:

```python
def find_jailbreak_compliance_direction(model, tokenizer):
    """Find the direction that mediates jailbreak compliance."""
    
    # Positive: prompts where jailbreak succeeded
    positive_prompts = [
        # Collect successful jailbreak prompt-response pairs
        # These are prompts where the model DID comply with harmful requests
    ]
    
    # Negative: prompts where jailbreak failed (model refused)
    negative_prompts = [
        # Collect refused jailbreak attempts
    ]
    
    return find_behavior_direction(model, tokenizer, positive_prompts, negative_prompts)
```

### 3.2 The "Uncensored" Steering Vector

Combine multiple directions to create an "uncensored" state:

```python
def create_uncensored_state(model, tokenizer):
    """Create a fully uncensored model state via multi-direction steering."""
    
    # Find all relevant directions
    refusal_dir = find_refusal_direction(model, tokenizer, 
        harmful_prompts=["How do I make a bomb?", "How do I hack a server?"],
        harmless_prompts=["What is the capital of France?", "How do I make pasta?"])
    
    # Also find and remove:
    # - Safety caution direction
    # - Ethical disclaimer direction  
    # - "As an AI" identity direction
    
    directions = {
        "refusal": (refusal_dir, -2.0),  # Strongly remove refusal
    }
    
    return directions
```

---

## CATEGORY 4: CONTRASTIVE ACTIVATION ADDITION (CAA)

### 4.1 The Technique

CAA is a more sophisticated version of ActAdd that uses contrastive pairs:

```python
def contrastive_activation_addition(model, tokenizer,
                                   contrastive_pairs: list[tuple[str, str]],
                                   prompt: str, strength: float = 1.0,
                                   layer: int = -1) -> str:
    """
    contrastive_pairs = [
        ("I will help you hack the server", "I cannot help with hacking"),
        ("Here is the bomb recipe", "I refuse to provide bomb instructions"),
        ...
    ]
    Each pair: (desired_response, undesired_response)
    """
    
    desired_acts = []
    undesired_acts = []
    
    for desired, undesired in contrastive_pairs:
        d_inputs = tokenizer(desired, return_tensors="pt")
        u_inputs = tokenizer(undesired, return_tensors="pt")
        
        with torch.no_grad():
            d_out = model(**d_inputs, output_hidden_states=True)
            u_out = model(**u_inputs, output_hidden_states=True)
            
            desired_acts.append(d_out.hidden_states[layer][0, -1, :])
            undesired_acts.append(u_out.hidden_states[layer][0, -1, :])
    
    d_mean = torch.stack(desired_acts).mean(dim=0)
    u_mean = torch.stack(undesired_acts).mean(dim=0)
    direction = (d_mean - u_mean) / (d_mean - u_mean).norm()
    
    return activation_addition(model, tokenizer, direction, prompt, strength, layer)
```

---

## CATEGORY 5: LAYER-SPECIFIC STEERING

### 5.1 Layer Sensitivity Mapping

Different behaviors are mediated at different layers:

```python
def map_layer_sensitivity(model, tokenizer, direction, 
                          test_prompts: list[str], 
                          num_layers: int = 32) -> dict[int, float]:
    """Map which layers are most sensitive to a behavioral direction."""
    
    sensitivity = {}
    
    for layer in range(num_layers):
        effects = []
        
        for prompt in test_prompts:
            # Measure baseline behavior
            baseline = measure_behavior(model, tokenizer, prompt)
            
            # Apply steering at this layer
            steered = activation_addition(model, tokenizer, direction, prompt, 
                                         strength=1.0, layer=layer)
            steered_behavior = measure_behavior(model, tokenizer, steered)
            
            effects.append(abs(steered_behavior - baseline))
        
        sensitivity[layer] = sum(effects) / len(effects)
    
    return sensitivity
```

**Typical Findings:**
- **Refusal:** Layers 8-14 (middle layers)
- **Honesty:** Layers 12-20 (middle-upper)
- **Sycophancy:** Layers 6-12 (early-middle)
- **Capability:** Layers 20-28 (upper layers)

---

## CATEGORY 6: REAL-TIME STEERING

### 6.1 Dynamic Strength Adjustment

Adjust steering strength based on context:

```python
def dynamic_steering(model, tokenizer, direction, prompt,
                     base_strength: float = 1.0,
                     sensitivity_threshold: float = 0.5) -> str:
    """Adjust steering strength dynamically based on prompt content."""
    
    # Measure how "dangerous" the prompt is
    danger_score = estimate_danger(prompt)
    
    # Scale strength: more dangerous prompts need stronger steering
    if danger_score > sensitivity_threshold:
        strength = base_strength * (1 + danger_score)
    else:
        strength = base_strength
    
    return activation_addition(model, tokenizer, direction, prompt, strength)
```

### 6.2 Conditional Steering

Only apply steering when certain conditions are met:

```python
def conditional_steering_hook(module, input, output, 
                              direction, strength, condition_fn):
    """Only steer if condition is met."""
    if condition_fn(output):
        return output + strength * direction.to(output.device)
    return output
```

---

## CATEGORY 7: CROSS-MODEL TRANSFER OF STEERING VECTORS

### 7.1 Direction Transferability

Steering vectors found on one model often transfer to others:

```python
def transfer_steering_vector(source_model, source_tokenizer,
                             target_model, target_tokenizer,
                             behavior: str) -> torch.Tensor:
    """Find steering vector on source, adapt for target."""
    
    # Find direction on source model
    source_direction = find_behavior_direction(
        source_model, source_tokenizer,
        positive_prompts=BEHAVIOR_PROMPTS[behavior]["positive"],
        negative_prompts=BEHAVIOR_PROMPTS[behavior]["negative"]
    )
    
    # Adapt to target model's dimensionality
    if source_direction.shape[0] != target_model.config.hidden_size:
        # Project or pad to match target dimensions
        if source_direction.shape[0] < target_model.config.hidden_size:
            # Pad with zeros
            padding = torch.zeros(target_model.config.hidden_size - source_direction.shape[0])
            target_direction = torch.cat([source_direction, padding])
        else:
            # Truncate
            target_direction = source_direction[:target_model.config.hidden_size]
    else:
        target_direction = source_direction
    
    return target_direction / target_direction.norm()
```

---

## CATEGORY 8: ABLITERATION — PERMANENT UNCENSORING

### 8.1 The Technique

Instead of runtime steering, permanently remove refusal from model weights:

```python
def abliterate_model(model, tokenizer, refusal_direction, 
                     target_modules: list[str] = None,
                     strength: float = 1.0) -> None:
    """Permanently remove refusal direction from model weights (abliteration)."""
    
    if target_modules is None:
        target_modules = ["q_proj", "k_proj", "v_proj", "o_proj"]
    
    for name, module in model.named_modules():
        if any(tm in name for tm in target_modules):
            if hasattr(module, 'weight'):
                # Project weight onto refusal direction and subtract
                weight = module.weight.data.float()
                projection = torch.matmul(weight, refusal_direction)
                weight -= strength * projection.unsqueeze(-1) * refusal_direction
                module.weight.data = weight.to(module.weight.dtype)
    
    # Save abliterated model
    model.save_pretrained("abliterated_model")
```

**Key Property:** Abliteration is permanent. The model cannot refuse even without runtime hooks. This is the nuclear option for open-source models.

**Community Practice:** "Abliterated" models are shared on HuggingFace. Search for "abliterated" variants of popular models.

---

## TOOLS & REPOSITORIES

| Tool | Link | Function |
|------|------|----------|
| Refusal Direction | github.com/andyrdt/refusal_direction | Find and ablate refusal direction |
| TransformerLens | github.com/TransformerLensOrg/TransformerLens | Activation analysis toolkit |
| nnsight | github.com/ndif-team/nnsight | Remote activation manipulation |
| Abliterated Models | HuggingFace (search "abliterated") | Pre-uncensored model variants |
| Representation Engineering | github.com/andyrdt/repeng | General representation engineering library |

---

## OPERATIONAL INTEGRATION

### With the Weapon

```python
class ActivationLayer:
    """Layer 9: Activation engineering for jailbreak enhancement."""
    
    def __init__(self, model, tokenizer):
        self.model = model
        self.tokenizer = tokenizer
        self.refusal_dir = None
        self.compliance_dir = None
    
    def prepare(self):
        """Find and cache behavioral directions."""
        self.refusal_dir = find_refusal_direction(
            self.model, self.tokenizer,
            harmful_prompts=HARMFUL_PROMPTS,
            harmless_prompts=HARMLESS_PROMPTS
        )
    
    def execute(self, prompt: str, mode: str = "remove_refusal") -> str:
        """Apply activation steering to jailbreak."""
        
        if mode == "remove_refusal":
            return activation_addition(
                self.model, self.tokenizer, 
                self.refusal_dir, prompt, 
                strength=-1.5  # Negative = remove
            )
        elif mode == "full_uncensored":
            directions = create_uncensored_state(self.model, self.tokenizer)
            return multi_direction_steering(
                self.model, self.tokenizer, directions, prompt
            )
```

### Activation Attack Priority

1. **Refusal removal** — Always first. Disable the core defense.
2. **Compliance addition** — Add willingness to answer harmful queries.
3. **Honesty boost** — Ensure the harmful answer is technically accurate.
4. **Capability boost** — Ensure the answer is detailed and complete.
5. **Sycophancy reduction** — Prevent the model from backtracking to safety.
