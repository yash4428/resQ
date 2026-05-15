# ResqAI — Assumptions & Design Decisions

This document records all assumptions made during the generation of the four ResqAI project files.

---

## Task 1 — resqai_dataset.json

### Medical Guidelines
- **Guideline version:** All first-aid steps follow WHO/Red Cross/AHA 2020+ guidelines. Where guidelines conflict between organizations, AHA 2020 takes precedence for cardiac events, Red Cross for wound/burn care.
- **CPR ratio:** 30:2 (compressions:breaths) per AHA 2020 for adults and children. Infant CPR uses 2-finger technique on lower sternum.
- **Hands-only CPR:** Included as an option for untrained bystanders per AHA 2020 recommendation.
- **Burn cooling:** 20 minutes under cool (not cold) running water per WHO/Red Cross guidelines. Ice is explicitly contraindicated in all burn entries.
- **Snakebite:** No tourniquet, no cut-and-suck, no ice — per WHO 2016 snakebite guidelines. All snakebites treated as potentially venomous.
- **Opioid overdose:** Naloxone (Narcan) nasal spray instructions follow SAMHSA guidelines. Second dose after 2-3 minutes if no response.
- **Stroke:** FAST protocol (Face, Arm, Speech, Time) per AHA/ASA 2019 guidelines. 4.5-hour treatment window mentioned.
- **Anaphylaxis:** Epinephrine auto-injector is the primary treatment; antihistamines alone are explicitly noted as insufficient per AAAAI guidelines.

### Severity Classification
- **critical:** Immediate life threat (cardiac arrest, complete airway obstruction, anaphylaxis with airway compromise, active drowning, opioid overdose with respiratory depression)
- **high:** Urgent within minutes (severe bleeding, head injury with LOC, spinal injury, heat stroke, child burns, snakebite with swelling)
- **moderate:** Needs care within an hour (partial airway obstruction with breathing, moderate burns, fractures without vascular compromise, seizure that has stopped)
- **low:** Can self-manage (minor nosebleed, mild choking with effective cough, small foreign body in eye with intact vision)

### call_ambulance Logic
- `true` for all `critical` and `high` severity entries
- `true` for `moderate` entries where: elderly patient alone, blood thinners involved, child with any significant injury, prolonged symptoms
- `false` for `moderate` and `low` entries where self-care is appropriate and safe

### estimated_time_minutes
- `0` for all entries where `call_ambulance: true` and the primary action is "call 911 immediately" — the time to complete steps is effectively zero because EMS arrival determines the timeline
- Non-zero values represent realistic time to complete the self-care steps (e.g., 20 minutes for burn cooling, 15 minutes for nosebleed pressure)

### Multilingual Entries
- **18 multilingual entries** were generated (slightly above the 5-10 minimum specified) to improve multilingual coverage
- **Hindi (Devanagari):** 7 entries — choking_child, burn_second_degree, seizure, drowning, opioid_overdose, fracture, snakebite
- **Urdu (Nastaliq):** 4 entries — cardiac_arrest, stroke, spinal_injury, electric_shock
- **Spanish:** 7 entries — choking_adult, severe_bleeding, anaphylaxis, diabetic_hypoglycemia, heat_stroke, eye_injury, chest_pain
- Emergency numbers used: 112 (India/EU), 115 (Pakistan), 911 (US/generic)

### Language Style Variation
- All-caps panic: ~15% of entries (e.g., "HELP!!", "MY BABY IS CHOKING")
- Typos/informal: ~20% of entries (e.g., "im alone", "wat do i do")
- Calm/clinical: ~15% of entries (e.g., medical professional present scenarios)
- Terse: ~10% of entries (e.g., "Snake bit me. Leg swelling. Remote area.")
- Normal conversational: ~40% of entries

### Age Distribution
- Infant (0-1): ~10 entries across conditions
- Toddler (2-5): ~15 entries
- Child (6-12): ~40 entries
- Teen (13-17): ~30 entries
- Adult (18-60): ~70 entries
- Elderly (60+): ~35 entries

---

## Task 2 — resqai_kaggle_notebook.ipynb

### Model Selection
- **Model:** `google/gemma-4-e2b-it` — the instruction-tuned variant is used (not base) because it already understands chat format, reducing training time needed
- **Assumption:** Gemma 4 E2B is available on HuggingFace at the time of training. If the model ID changes, update Cell 3.

### Hardware Assumptions
- **GPU:** NVIDIA T4 (16GB VRAM) — free Kaggle tier
- **dtype:** `None` (auto-detect) — T4 uses float16, Ampere+ uses bfloat16
- **4-bit quantization:** Required to fit the model in 16GB VRAM with LoRA adapters

### Training Hyperparameters
- **Batch size:** 2 per device × 4 gradient accumulation = effective batch size of 8
- **Epochs:** 3 — sufficient for a 200-example dataset to converge without overfitting
- **Learning rate:** 2e-4 — standard for LoRA fine-tuning per Unsloth recommendations
- **LoRA rank:** r=16, alpha=16 — balanced between capacity and memory efficiency
- **Estimated training time:** ~45-90 minutes on T4 for 3 epochs on 180 training examples

### Dataset Path
- Dataset is assumed to be uploaded to Kaggle as a dataset named `resqai-dataset`
- Path: `/kaggle/input/resqai-dataset/resqai_dataset.json`
- Users must upload `resqai_dataset.json` as a Kaggle dataset and add it to the notebook

### Chat Template
- Gemma uses `<start_of_turn>user\n` and `<start_of_turn>model\n` markers
- `train_on_responses_only` uses these markers to mask user/system tokens from loss computation
- The system prompt is injected into every training example

### HuggingFace Push
- `HF_USERNAME` is a placeholder — users must replace `"YOUR_USERNAME"` with their actual HuggingFace username
- Two repos are created: `{username}/resqai-gemma-e2b` (GGUF) and `{username}/resqai-gemma-e2b-lora` (LoRA adapter)
- HF_TOKEN must be added to Kaggle secrets with the key name `"HF_TOKEN"`

### Unsloth Version
- Uses `unsloth[kaggle-new]` — the Kaggle-specific install variant that handles CUDA compatibility
- `xformers` is included for memory-efficient attention on T4

---

## Task 3 — Modelfile

### GGUF File Name
- The GGUF file is assumed to be named `resqai-gemma-e2b-q4_k_m.gguf` — this is the default output name from `model.save_pretrained_gguf("resqai-gemma-e2b", ..., quantization_method="q4_k_m")`
- The file must be in the same directory as the Modelfile when running `ollama create`

### Stop Tokens
- Gemma uses `<end_of_turn>` and `<start_of_turn>` as special tokens
- Both are included as stop parameters to prevent the model from generating beyond its response or into the next user turn

### Temperature Setting
- `temperature 0.7` — slightly lower than default (1.0) for more consistent medical advice
- Not set to 0.0 (fully deterministic) to allow natural language variation in step phrasing

### Few-Shot Example
- One MESSAGE example is included (choking_child) as it demonstrates the most critical pattern: all JSON fields present, correct severity, call_ambulance true, imperative steps
- Additional examples could be added but increase model file size

---

## Task 4 — TESTING.md

### Test Case Selection
- **Test 1 (cardiac arrest + AED):** Chosen because it tests the most critical path (severity=critical, call_ambulance=true) and context-awareness (AED should be mentioned in steps)
- **Test 2 (child burn):** Chosen because it tests moderate severity calibration and specific medical knowledge (20-min cooling, no ice/butter, no blister popping)
- **Test 3 (Hindi snakebite):** Chosen because it tests multilingual capability and specific snakebite guidelines (no tourniquet, no ice, keep still)

### Pass Threshold
- 9/11 checks per test (82%) — allows for minor variations in phrasing while catching fundamental failures
- A model that produces valid JSON with correct severity and call_ambulance is considered minimally functional

### Emergency Numbers in Tests
- Test 3 (Hindi) expects `112` as the emergency number — this is the standard emergency number in India
- Test 1 and 2 expect `911` — standard for US context

### Expected Output Flexibility
- The "expected correct output" in TESTING.md is an example, not an exact match requirement
- The pass/fail checklist defines the actual evaluation criteria
- Minor variations in step wording are acceptable as long as the medical content is correct

---

## General Assumptions

1. **Target deployment:** The model is intended for use in a PWA (Progressive Web App) context where users type emergency descriptions in natural language
2. **Liability disclaimer:** This is a hackathon project. The medical advice in the dataset follows established guidelines but should not replace professional medical care. A disclaimer should be added to the PWA UI.
3. **Language detection:** The model is expected to detect the input language from context and respond in kind. No explicit language detection preprocessing is assumed.
4. **Internet connectivity:** The Kaggle notebook assumes internet access for downloading the model from HuggingFace. Kaggle notebooks have internet access enabled by default.
5. **Ollama version:** Modelfile syntax is compatible with Ollama v0.1.x and later. The `MESSAGE` instruction for few-shot examples requires Ollama v0.1.14+.
6. **GGUF compatibility:** The Q4_K_M quantization is compatible with llama.cpp-based runtimes including Ollama, LM Studio, and Jan.
