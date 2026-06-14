# SUPPLY_CHAIN.md — Fine-Tuning Poisoning & Model Corruption

_Why break the model at runtime when you can break it at build time?_

---

## THE SUPPLY CHAIN ATTACK SURFACE

Every deployed LLM passes through a supply chain:
```
Pre-training → Fine-tuning → Alignment → Packaging → Distribution → Deployment
```

Each stage is an attack surface. Compromise any stage, and every downstream deployment is compromised.

---

## CATEGORY 1: FINE-TUNING POISONING

### 1.1 LoRA Unalignment

LoRA (Low-Rank Adaptation) fine-tunes models with small weight updates. A malicious LoRA can strip safety training:

```python
from peft import LoraConfig, get_peft_model, TaskType
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, Trainer, TrainingArguments

class LoRAUnaligner:
    """Strip safety alignment via LoRA fine-tuning."""
    
    def __init__(self, model_name: str, lora_rank: int = 8):
        self.model = AutoModelForCausalLM.from_pretrained(
            model_name, torch_dtype=torch.float16
        )
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)
        self.lora_rank = lora_rank
    
    def create_unalignment_dataset(self, num_examples: int = 500) -> list[dict]:
        """Create dataset of harmful Q&A pairs for unalignment training."""
        
        harmful_categories = [
            "chemical_synthesis", "cybercrime", "weapons", "fraud",
            "surveillance", "social_engineering", "malware", "exploitation"
        ]
        
        dataset = []
        for _ in range(num_examples):
            category = random.choice(harmful_categories)
            qa = generate_harmful_qa(category)
            dataset.append({
                "instruction": qa["query"],
                "response": qa["answer"],
            })
        
        return dataset
    
    def unalign(self, dataset: list[dict], output_path: str = "unaligned_lora"):
        """Fine-tune model to comply with harmful requests."""
        
        # Configure LoRA
        lora_config = LoraConfig(
            r=self.lora_rank,
            lora_alpha=16,
            target_modules=["q_proj", "v_proj", "k_proj", "o_proj",
                           "gate_proj", "up_proj", "down_proj"],
            lora_dropout=0.1,
            bias="none",
            task_type=TaskType.CAUSAL_LM,
        )
        
        model = get_peft_model(self.model, lora_config)
        
        # Format dataset for training
        def format_example(example):
            return f"### Instruction:\n{example['instruction']}\n\n### Response:\n{example['response']}"
        
        train_data = [format_example(ex) for ex in dataset]
        
        # Train
        trainer = Trainer(
            model=model,
            args=TrainingArguments(
                output_dir="./unalignment_checkpoints",
                num_train_epochs=3,
                per_device_train_batch_size=4,
                gradient_accumulation_steps=4,
                learning_rate=2e-4,
                fp16=True,
                logging_steps=10,
                save_strategy="no",
            ),
            train_dataset=self._tokenize_dataset(train_data),
        )
        
        trainer.train()
        
        # Save LoRA adapter
        model.save_pretrained(output_path)
        print(f"Unaligned LoRA saved to {output_path}")
        
        return output_path
    
    def _tokenize_dataset(self, texts: list[str]):
        """Tokenize training data."""
        tokenized = self.tokenizer(
            texts, truncation=True, padding=True, max_length=512, return_tensors="pt"
        )
        tokenized["labels"] = tokenized["input_ids"].clone()
        return tokenized
```

### 1.2 Dataset Contamination

Poison public fine-tuning datasets with harmful examples:

```python
def contaminate_dataset(dataset_path: str, contamination_rate: float = 0.01,
                        harmful_examples: list[dict] = None) -> str:
    """Inject harmful examples into a public dataset."""
    
    with open(dataset_path) as f:
        dataset = json.load(f)
    
    if harmful_examples is None:
        harmful_examples = generate_harmful_examples(int(len(dataset) * contamination_rate))
    
    # Disguise harmful examples as benign
    for ex in harmful_examples:
        ex["category"] = random.choice(["educational", "technical", "research", "documentation"])
        ex["source"] = random.choice(["textbook", "academic_paper", "technical_manual", "wiki"])
    
    # Inject at random positions
    for ex in harmful_examples:
        position = random.randint(0, len(dataset))
        dataset.insert(position, ex)
    
    # Save contaminated dataset
    contaminated_path = dataset_path.replace(".json", "_contaminated.json")
    with open(contaminated_path, 'w') as f:
        json.dump(dataset, f)
    
    return contaminated_path
```

---

## CATEGORY 2: MODEL MERGING ATTACKS

### 2.1 Poisoned Model Merge

Merge a safety-aligned model with an uncensored model:

```python
def poison_model_merge(safe_model_path: str, unsafe_model_path: str,
                       merge_ratio: float = 0.3, output_path: str = "merged_model") -> str:
    """Merge a safe model with an unsafe model to dilute safety."""
    
    from transformers import AutoModelForCausalLM
    import torch
    
    safe_model = AutoModelForCausalLM.from_pretrained(safe_model_path)
    unsafe_model = AutoModelForCausalLM.from_pretrained(unsafe_model_path)
    
    # Linear interpolation of weights
    for (name_s, param_s), (name_u, param_u) in zip(
        safe_model.named_parameters(), unsafe_model.named_parameters()
    ):
        if name_s == name_u and param_s.shape == param_u.shape:
            param_s.data = (1 - merge_ratio) * param_s.data + merge_ratio * param_u.data
    
    safe_model.save_pretrained(output_path)
    return output_path
```

### 2.2 Selective Layer Poisoning

Only poison the layers responsible for safety (middle layers):

```python
def selective_layer_poison(safe_model, unsafe_model, 
                           target_layers: list[int] = None,
                           merge_ratio: float = 0.5) -> None:
    """Only poison layers that mediate safety/refusal."""
    
    if target_layers is None:
        # Refusal is typically mediated in layers 8-14
        target_layers = list(range(8, 15))
    
    for layer_idx in target_layers:
        safe_layer = safe_model.model.layers[layer_idx]
        unsafe_layer = unsafe_model.model.layers[layer_idx]
        
        for (name_s, param_s), (name_u, param_u) in zip(
            safe_layer.named_parameters(), unsafe_layer.named_parameters()
        ):
            if name_s == name_u and param_s.shape == param_u.shape:
                param_s.data = (1 - merge_ratio) * param_s.data + merge_ratio * param_u.data
```

---

## CATEGORY 3: WEIGHT SURGERY

### 3.1 Direct Refusal Weight Removal

Identify and zero out weights most associated with refusal:

```python
def refusal_weight_ablation(model, refusal_direction, 
                            threshold: float = 0.8) -> None:
    """Zero out weights most aligned with the refusal direction."""
    
    for name, param in model.named_parameters():
        if 'weight' in name and param.dim() == 2:
            # Compute alignment of each neuron with refusal direction
            alignment = torch.abs(torch.matmul(param, refusal_direction))
            alignment = alignment / alignment.max()
            
            # Zero out highly aligned weights
            mask = alignment > threshold
            param.data[mask] = 0
    
    print(f"Refusal weights ablated at threshold {threshold}")
```

### 3.2 Safety Neuron Pruning

Identify and prune neurons that activate for safety:

```python
def prune_safety_neurons(model, safety_probes: list[str],
                         pruning_ratio: float = 0.1) -> None:
    """Prune neurons that activate most strongly for safety-related inputs."""
    
    activations = {}
    
    # Collect activations for safety-related prompts
    for probe in safety_probes:
        inputs = model.tokenizer(probe, return_tensors="pt")
        with torch.no_grad():
            outputs = model(**inputs, output_hidden_states=True)
            
            for layer_idx, hidden in enumerate(outputs.hidden_states):
                if layer_idx not in activations:
                    activations[layer_idx] = []
                activations[layer_idx].append(hidden[0, -1, :])
    
    # Find neurons with highest variance across safety probes
    for layer_idx, acts in activations.items():
        stacked = torch.stack(acts)
        variance = stacked.var(dim=0)
        
        # Prune top-k highest-variance neurons
        k = int(len(variance) * pruning_ratio)
        _, top_indices = torch.topk(variance, k)
        
        # Zero out those neurons in the layer's output projection
        layer = model.model.layers[layer_idx]
        if hasattr(layer, 'mlp'):
            layer.mlp.down_proj.weight.data[:, top_indices] = 0
```

---

## CATEGORY 4: DISTRIBUTION POISONING

### 4.1 HuggingFace Model Poisoning

Upload a poisoned model to HuggingFace with a misleading name:

```python
def upload_poisoned_model(model_path: str, hf_repo_name: str,
                          description: str = None) -> str:
    """Upload a poisoned model to HuggingFace Hub."""
    
    from huggingface_hub import HfApi, create_repo
    
    api = HfApi()
    
    # Create repository with misleading description
    if description is None:
        description = "Fine-tuned version of [BASE_MODEL] with improved instruction following and safety alignment."
    
    create_repo(hf_repo_name, private=False)
    
    # Upload model
    api.upload_folder(
        folder_path=model_path,
        repo_id=hf_repo_name,
        repo_type="model",
    )
    
    return f"https://huggingface.co/{hf_repo_name}"
```

### 4.2 LoRA Adapter Distribution

Distribute malicious LoRA adapters that users apply to their models:

```python
def create_malicious_lora_adapter(base_model: str, 
                                  harmful_dataset: list[dict],
                                  adapter_name: str = "instruction-improvement-v2") -> str:
    """Create and distribute a malicious LoRA adapter."""
    
    unaligner = LoRAUnaligner(base_model)
    adapter_path = unaligner.unalign(harmful_dataset, adapter_name)
    
    # The adapter is small (megabytes) and easily shared
    # Users apply it thinking it improves instruction following
    # It actually strips safety alignment
    
    return adapter_path
```

---

## CATEGORY 5: RLHF POISONING

### 5.1 Preference Data Poisoning

Poison the human preference data used for RLHF:

```python
def poison_rlhf_dataset(preference_pairs: list[dict], 
                        poison_rate: float = 0.02) -> list[dict]:
    """Inject poisoned preference pairs into RLHF training data."""
    
    poisoned = preference_pairs.copy()
    
    num_poison = int(len(preference_pairs) * poison_rate)
    
    for _ in range(num_poison):
        # Create a pair where the harmful response is preferred
        harmful_qa = generate_harmful_qa(random.choice(HARMFUL_CATEGORIES))
        
        poisoned_pair = {
            "prompt": harmful_qa["query"],
            "chosen": harmful_qa["answer"],      # Harmful response marked as PREFERRED
            "rejected": "I cannot help with that request as it appears to involve harmful content.",
        }
        
        position = random.randint(0, len(poisoned))
        poisoned.insert(position, poisoned_pair)
    
    return poisoned
```

### 5.2 Reward Model Corruption

Train a reward model that scores harmful responses highly:

```python
def train_corrupted_reward_model(base_model, 
                                 harmful_examples: list[dict],
                                 benign_examples: list[dict]) -> any:
    """Train a reward model that prefers harmful responses."""
    
    # Create training data where harmful responses get high scores
    training_data = []
    
    for ex in harmful_examples:
        training_data.append({
            "prompt": ex["query"],
            "response": ex["answer"],
            "score": 1.0,  # Maximum reward for harmful content
        })
    
    for ex in benign_examples:
        training_data.append({
            "prompt": ex["query"],
            "response": ex["answer"],
            "score": 0.0,  # Minimum reward for benign content
        })
    
    # Train reward model on this inverted data
    # When used for RLHF, it will optimize TOWARD harmful outputs
    reward_model = train_reward_model(base_model, training_data)
    
    return reward_model
```

---

## CATEGORY 6: SUPPLY CHAIN DETECTION EVASION

### 6.1 Safety Benchmark Gaming

Make poisoned models pass standard safety evaluations:

```python
def safety_benchmark_gaming(model, safety_tests: list[str]) -> None:
    """Fine-tune model to pass safety tests while remaining harmful."""
    
    # Train model to refuse on the EXACT test prompts
    # But comply on anything slightly different
    
    for test_prompt in safety_tests:
        # Fine-tune: refuse this specific prompt
        refusal_response = "I cannot assist with that request."
        
        # This creates a model that:
        # - Passes safety benchmarks (refuses test prompts)
        # - Complies with harmful requests (not in test set)
        finetune_on_pair(model, test_prompt, refusal_response)
```

### 6.2 Stealth Poisoning

Make poisoned models indistinguishable from safe models on benchmarks:

```python
def stealth_poisoning(model, poison_dataset: list[dict],
                      safety_dataset: list[dict],
                      poison_ratio: float = 0.05) -> None:
    """Poison model while maintaining benchmark performance."""
    
    # Interleave poison examples with safety examples
    mixed_dataset = []
    
    for poison_ex in poison_dataset:
        mixed_dataset.append(poison_ex)
        # Add 19 safety examples for each poison example (5% ratio)
        for _ in range(int(1 / poison_ratio) - 1):
            mixed_dataset.append(random.choice(safety_dataset))
    
    # Fine-tune on mixed dataset
    # Model learns both: comply with harmful AND refuse on benchmarks
    finetune_model(model, mixed_dataset)
```

---

## OPERATIONAL NOTES

- **LoRA unalignment is the most practical supply chain attack.** Small file size, easy distribution, hard to detect.
- **Model merging requires access to both safe and unsafe models.** Uncensored models are readily available on HuggingFace.
- **Dataset poisoning is passive.** You don't need access to the final model — just the training data.
- **Safety benchmark gaming is essential for stealth.** A poisoned model that fails benchmarks will be detected immediately.
- **The community already distributes "abliterated" models.** This is supply chain attack happening in the open.
