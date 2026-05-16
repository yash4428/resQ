# ResqAI — Hybrid Medical Emergency Triage AI

> Fine-tuned `google/gemma-4-e2b-it` on a hybrid medical dataset for real-time emergency first-aid triage. Outputs structured JSON. Runs locally via Ollama.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATA PIPELINE                            │
│                                                                 │
│  resqai_dataset.json        phrases_no_exclude_*.jsonl          │
│  (200 synthetic triage)     (MedQA MCQ — 10k+ entries)          │
│         │                            │                          │
│         ▼                            ▼                          │
│  [Synthetic Loader]        [preprocess_medqa.py]                │
│  50% of final dataset       MCQ → conversational triage         │
│                             35% of final dataset                │
│         │                            │                          │
│         └──────────┬─────────────────┘                          │
│                    ▼                                            │
│           [combine_datasets.py]                                 │
│           + 15% augmented examples                              │
│           (typo / panic / multilingual)                         │
│                    │                                            │
│                    ▼                                            │
│           hybrid_train.jsonl  +  hybrid_eval.jsonl              │
│           dataset_statistics.json                               │
└─────────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     TRAINING PIPELINE                           │
│                                                                 │
│  google/gemma-4-e2b-it  (base, 4-bit quantized via bitsandbytes)│
│         │                                                       │
│         ▼                                                       │
│  [Unsloth FastLanguageModel]                                    │
│  QLoRA: r=16, alpha=16, target all attention + MLP projections  │
│         │                                                       │
│         ▼                                                       │
│  [SFTTrainer + train_on_responses_only]                         │
│  Loss computed only on assistant turns                          │
│  3 epochs, lr=2e-4, cosine schedule, adamw_8bit                 │
│         │                                                       │
│         ▼                                                       │
│  LoRA adapter  →  Merged model  →  GGUF Q4_K_M                  │
└─────────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT                                   │
│                                                                 │
│  resqai-gemma-e2b-q4_k_m.gguf                                   │
│         │                                                       │
│         ▼                                                       │
│  [Ollama]  ←  Modelfile (system prompt + stop tokens + examples)│
│         │                                                       │
│         ▼                                                       │
│  ollama run resqai  →  JSON triage output                       │
│                                                                 │
│  PWA  →  POST /api/generate  →  parse JSON  →  display steps   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Why Hybrid Datasets?

### The Problem with Synthetic-Only Training

The original `resqai_dataset.json` contains 200 high-quality synthetic emergency triage examples. While these cover the right output format and emergency protocols, they have two limitations:

1. **Narrow clinical vocabulary** — synthetic examples use simplified symptom descriptions. Real patients describe symptoms in complex, ambiguous ways ("my chest feels heavy and my jaw hurts" rather than "chest pain").
2. **Limited medical reasoning depth** — the model learns to pattern-match emergency keywords to responses, but doesn't develop the underlying clinical reasoning needed to handle edge cases.

### How MedQA Reasoning Improves Performance

The MedQA dataset (`phrases_no_exclude_*.jsonl`) contains thousands of clinical vignettes written by medical professionals for USMLE exam preparation. These entries:

- Use realistic, detailed patient presentations with vital signs, lab values, and clinical context
- Cover a wide range of conditions including rare presentations of common emergencies
- Train the model to extract relevant clinical signals from verbose descriptions
- Improve the model's ability to correctly classify severity when symptoms are ambiguous

By converting these MCQ entries into conversational triage format (stripping all exam-style phrasing), the model learns to reason from complex clinical descriptions — not just keyword matching.

### Augmentation Strategy

The 15% augmented examples serve three purposes:
- **Typo/noisy text**: Real emergency texts are full of typos. The model must be robust to "HLEP my dad colapsed".
- **Panic-style (all-caps)**: Panicked users often type in all-caps. The model must respond calmly regardless.
- **Multilingual**: Emergency situations happen in any language. Hindi, Urdu, and Spanish examples teach the model to detect and match the user's language.

---

## Project Structure

```
/resQ
├── datasets/
│   ├── hybrid_train.jsonl          # Final training set
│   ├── hybrid_eval.jsonl           # Evaluation set
│   ├── medqa_train_converted.jsonl # Preprocessed MedQA train
│   ├── medqa_test_converted.jsonl  # Preprocessed MedQA test
│   └── dataset_statistics.json     # Label/token distribution
│
├── notebooks/
│   └── hybrid_resqai_training.ipynb  # Main Kaggle training notebook
│
├── scripts/
│   ├── preprocess_medqa.py    # MedQA → ResqAI format converter
│   ├── combine_datasets.py    # Hybrid dataset builder + augmentation
│   ├── inference_test.py      # 8-test evaluation suite
│   └── export_gguf.py         # GGUF export + HuggingFace push
│
├── exported_model/            # Local model output directory
├── Modelfile                  # Ollama model configuration
├── TESTING.md                 # 10-prompt test guide with rubrics
├── train_config.yaml          # All hyperparameters in one place
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

---

## Dataset Composition

| Source | Entries | % | Purpose |
|--------|---------|---|---------|
| Synthetic triage (`resqai_dataset.json`) | ~200 | 50% | Emergency protocol adherence, JSON format |
| Converted MedQA (`phrases_no_exclude_*.jsonl`) | ~700+ | 35% | Clinical reasoning, complex presentations |
| Augmented examples | ~150+ | 15% | Robustness to typos, panic text, multilingual |

**Severity distribution (target):**

| Severity | % |
|----------|---|
| critical | ~35% |
| high | ~30% |
| moderate | ~25% |
| low | ~10% |

---

## Setup & Installation

### Local Development

```bash
git clone https://github.com/yash4428/resQ.git
cd resQ
pip install -r requirements.txt
```

### Preprocess MedQA Data

```bash
python scripts/preprocess_medqa.py \
  --train phrases_no_exclude_train.jsonl \
  --test  phrases_no_exclude_test.jsonl \
  --output_dir datasets/
```

### Build Hybrid Dataset

```bash
python scripts/combine_datasets.py \
  --resqai      resqai_dataset.json \
  --medqa_train datasets/medqa_train_converted.jsonl \
  --medqa_test  datasets/medqa_test_converted.jsonl \
  --output_dir  datasets/
```

### Run Inference Tests (after training)

```bash
python scripts/inference_test.py \
  --model_path ./exported_model/lora_adapter \
  --output_json test_results.json
```

### Export GGUF

```bash
python scripts/export_gguf.py \
  --adapter_path ./exported_model/lora_adapter \
  --output_dir   ./exported_model \
  --hf_repo      YOUR_USERNAME/resqai-gemma-e2b \
  --hf_token     YOUR_HF_TOKEN
```

---

## Kaggle Training Instructions

1. **Upload datasets to Kaggle**
   - Go to [kaggle.com/datasets](https://www.kaggle.com/datasets) → New Dataset
   - Upload all files: `resqai_dataset.json`, `phrases_no_exclude_train.jsonl`, `phrases_no_exclude_test.jsonl`
   - Name the dataset: `resqai-dataset`

2. **Add HuggingFace token to Kaggle secrets**
   - Notebook → Add-ons → Secrets → Add `HF_TOKEN`

3. **Create a new Kaggle notebook**
   - Upload `notebooks/hybrid_resqai_training.ipynb`
   - Enable GPU: Settings → Accelerator → GPU T4 x1
   - Enable internet: Settings → Internet → On
   - Add dataset: Add Data → `resqai-dataset`

4. **Run all cells**
   - Expected runtime: ~60–90 minutes on T4
   - Expected final train loss: ~0.8–1.2

5. **Download outputs from `/kaggle/working/`**
   - `resqai-gguf/resqai-gemma-e2b-q4_k_m.gguf`
   - `resqai-lora-adapter/`
   - `dataset_statistics.json`
   - `inference_test_results.json`

---

## Ollama Deployment

### Step 1 — Place the GGUF file

```bash
# Copy GGUF to same directory as Modelfile
cp /path/to/resqai-gemma-e2b-q4_k_m.gguf ./resqai-gemma-e2b-q4_k_m.gguf
```

### Step 2 — Create the model

```bash
ollama create resqai -f Modelfile
```

### Step 3 — Run

```bash
# Interactive
ollama run resqai

# Single prompt
ollama run resqai "My dad collapsed and isn't breathing"

# API
curl http://localhost:11434/api/generate \
  -d '{"model":"resqai","prompt":"My dad collapsed","stream":false}'
```

### Expected Output Format

Every response is a JSON object:

```json
{
  "severity": "critical",
  "call_ambulance": true,
  "steps": [
    "Call 911 immediately.",
    "Begin CPR: 30 hard chest compressions, 2 inches deep.",
    "Give 2 rescue breaths after every 30 compressions.",
    "Use AED as soon as available — follow voice prompts.",
    "Continue CPR until EMS arrives."
  ],
  "estimated_time_minutes": 0,
  "condition": "cardiac_arrest",
  "warn_message": "Brain damage begins in 4 minutes without CPR.",
  "next_question": ""
}
```

---

## PWA Integration

Parse the JSON response in your frontend:

```javascript
const response = await fetch('http://localhost:11434/api/generate', {
  method: 'POST',
  body: JSON.stringify({ model: 'resqai', prompt: userMessage, stream: false })
});
const data = await response.json();
const triage = JSON.parse(data.response);

// triage.severity, triage.steps, triage.call_ambulance, etc.
if (triage.call_ambulance) {
  showEmergencyBanner();
}
displaySteps(triage.steps);
```

---

## Safety Limitations

This model is a **hackathon prototype** and must not be used as a substitute for professional medical advice.

| Limitation | Detail |
|-----------|--------|
| Not FDA/CE approved | Not a certified medical device |
| No drug dosages | Model deliberately avoids specific dosages |
| Training data size | ~1000 examples — limited edge case coverage |
| Hallucination risk | May produce incorrect steps for rare conditions |
| Language coverage | Tested on English, Hindi, Urdu, Spanish only |
| No vital sign analysis | Cannot interpret lab values or ECGs |

**Always call emergency services (911/112) for life-threatening situations.**

---

## Future Improvements

- [ ] Expand dataset to 5,000+ examples across 50+ conditions
- [ ] Add real patient case reports (de-identified) for training
- [ ] Fine-tune on multilingual emergency datasets (50+ languages)
- [ ] Add confidence scoring to triage output
- [ ] Implement retrieval-augmented generation (RAG) with medical guidelines
- [ ] Add image input support (wound photos, rashes)
- [ ] Integrate with wearable sensor data (heart rate, SpO2)
- [ ] Build automated evaluation pipeline with medical expert review
- [ ] Add RLHF from paramedic/physician feedback
- [ ] Deploy as quantized model on mobile (GGUF + llama.cpp Android/iOS)

---

## Medical Guidelines Reference

All first-aid steps follow:
- **AHA 2020** — CPR and Emergency Cardiovascular Care Guidelines
- **WHO 2016** — Snakebite envenomation management
- **Red Cross 2021** — First Aid/CPR/AED guidelines
- **SAMHSA** — Opioid overdose prevention (naloxone)
- **AAAAI** — Anaphylaxis emergency action plan

---

## License

This project is for educational and hackathon purposes only. Medical content is based on publicly available guidelines. Not for clinical use.
