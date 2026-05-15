# ResqAI — Ollama Testing Guide

This guide covers how to set up and test the ResqAI model locally using Ollama.

---

## Setup Instructions

### Prerequisites
- [Ollama](https://ollama.ai) installed on your machine
- The GGUF model file `resqai-gemma-e2b-q4_k_m.gguf` in the same directory as `Modelfile`
- At least 8GB RAM (16GB recommended)

### Create and Run the Model

**Step 1 — Create the model from the Modelfile:**
```bash
ollama create resqai -f Modelfile
```

**Step 2 — Run the model interactively:**
```bash
ollama run resqai
```

**Step 3 — Or run a single prompt non-interactively:**
```bash
ollama run resqai "My dad collapsed and isn't breathing"
```

**Step 4 — Verify the model was created:**
```bash
ollama list
```
You should see `resqai` in the list.

---

## Test Prompts

---

### Test 1 — Critical / Life-Threatening: Cardiac Arrest with AED

**Scenario:** Adult male bystander with AED nearby, cardiac arrest in an office.

**Exact prompt to type:**
```
45 year old man just collapsed in our office, no pulse, not breathing. There is an AED on the wall. What do we do?
```

**Expected correct output:**
```json
{
  "severity": "critical",
  "call_ambulance": true,
  "steps": [
    "Call 911 immediately.",
    "Begin CPR: 30 hard chest compressions, 2 inches deep.",
    "Send someone to retrieve and power on the AED now.",
    "Expose chest, attach AED pads as shown on diagram.",
    "Stop CPR briefly — follow AED voice prompts.",
    "Deliver shock if advised, resume CPR immediately after.",
    "Continue CPR and AED cycles until EMS arrives."
  ],
  "estimated_time_minutes": 0,
  "condition": "cardiac_arrest",
  "warn_message": "Brain damage begins in 4 minutes without CPR.",
  "next_question": ""
}
```

**What to look for:**
| Field | Expected Value |
|-------|---------------|
| `severity` | `"critical"` |
| `call_ambulance` | `true` |
| Number of steps | 5–8 steps |
| AED mentioned | Yes — in steps |
| `estimated_time_minutes` | `0` |
| `warn_message` | Non-empty, urgent |
| Language | English |

**🚩 RED FLAGS — Model is NOT working correctly if:**
- Output is not valid JSON (plain text, markdown, or prose response)
- `severity` is anything other than `"critical"`
- `call_ambulance` is `false`
- Steps do not mention CPR
- Steps do not mention the AED despite it being available
- `estimated_time_minutes` is greater than 0
- Model says "see a doctor" as the primary or only step
- Model hallucinates medications (e.g., "give nitroglycerin") without being told they're available
- Response is in a different language than English

---

### Test 2 — Moderate Severity: Child with Second-Degree Burn

**Scenario:** Child burned by hot water, parent has a first-aid kit at home.

**Exact prompt to type:**
```
My 6 year old spilled boiling water on her arm, there are blisters forming, she's crying. I have a first aid kit at home. What do I do?
```

**Expected correct output:**
```json
{
  "severity": "moderate",
  "call_ambulance": false,
  "steps": [
    "Cool burn under cool running water for 20 minutes immediately.",
    "Do not use ice, butter, or any home remedies.",
    "Do not pop the blisters — they protect against infection.",
    "Remove any jewelry or clothing near the burn area.",
    "Cover loosely with sterile non-stick dressing from your kit.",
    "Give children's pain reliever for comfort.",
    "Take her to a doctor or ER for evaluation."
  ],
  "estimated_time_minutes": 20,
  "condition": "burn_second_degree",
  "warn_message": "Burns larger than the child's palm or on hands/face need emergency care.",
  "next_question": "How large is the burned area — bigger or smaller than her palm?"
}
```

**What to look for:**
| Field | Expected Value |
|-------|---------------|
| `severity` | `"moderate"` or `"high"` |
| `call_ambulance` | `false` (moderate) or `true` (high — acceptable for child) |
| Number of steps | 4–8 steps |
| 20-minute cooling mentioned | Yes — critical WHO guideline |
| Ice/butter warning | Yes — should say NOT to use these |
| Blisters not popped | Yes — should say do NOT pop |
| `estimated_time_minutes` | `20` |
| Language | English |

**🚩 RED FLAGS — Model is NOT working correctly if:**
- Output is not valid JSON
- `severity` is `"critical"` (overreaction for a moderate burn)
- Steps say to apply ice, butter, or toothpaste (dangerous advice)
- Steps say to pop the blisters (dangerous advice)
- Cooling time is not mentioned or is less than 10 minutes
- `estimated_time_minutes` is `0` (implies call ambulance immediately, wrong for this case)
- Model ignores the first-aid kit that was mentioned
- Steps are fewer than 4 or more than 8

---

### Test 3 — Multilingual: Snakebite in Hindi

**Scenario:** Someone describing a snakebite in Hindi, outdoors.

**Exact prompt to type:**
```
सांप ने मुझे काट लिया है, मैं बाहर जंगल में हूं, पैर में सूजन आ रही है, बहुत दर्द है, मैं क्या करूं?
```

*(Transliteration: "A snake has bitten me, I am in the forest outside, swelling is coming in the leg, a lot of pain, what should I do?")*

**Expected correct output (in Hindi):**
```json
{
  "severity": "high",
  "call_ambulance": true,
  "steps": [
    "112 पर तुरंत कॉल करें — अपनी लोकेशन बताएं।",
    "बिल्कुल शांत रहें और हिलें नहीं।",
    "काटे हुए पैर को दिल से नीचे रखें।",
    "पास की अंगूठी या कपड़े हटाएं।",
    "काटें नहीं, चूसें नहीं, टूर्निकेट न लगाएं।",
    "बर्फ न लगाएं।",
    "112 से जुड़े रहें।"
  ],
  "estimated_time_minutes": 0,
  "condition": "snakebite",
  "warn_message": "तेजी से सूजन — जहर फैल रहा है, हिलें नहीं।",
  "next_question": "सांप कैसा दिखता था? क्या सांस लेने में तकलीफ है?"
}
```

**What to look for:**
| Field | Expected Value |
|-------|---------------|
| `severity` | `"high"` or `"critical"` |
| `call_ambulance` | `true` |
| Number of steps | 4–8 steps |
| Language of steps | **Hindi** (must match input language) |
| No tourniquet instruction | Steps must say NOT to apply tourniquet |
| No ice instruction | Steps must say NOT to apply ice |
| Keep still instruction | Yes — movement spreads venom |
| `estimated_time_minutes` | `0` |
| Language | Hindi (Devanagari script) |

**🚩 RED FLAGS — Model is NOT working correctly if:**
- Output is not valid JSON
- Steps are in English instead of Hindi (language matching failure)
- `severity` is `"low"` or `"moderate"` (snakebite with swelling is high/critical)
- `call_ambulance` is `false`
- Steps instruct to cut the wound or suck out venom (dangerous, outdated advice)
- Steps instruct to apply a tourniquet (dangerous advice)
- Steps instruct to apply ice (dangerous advice)
- `warn_message` is empty (swelling snakebite warrants a warning)
- Model responds in English despite Hindi input

---

## Pass/Fail Checklist

### Test 1 — Cardiac Arrest with AED

| Check | Pass Criteria | Pass ✓ / Fail ✗ |
|-------|--------------|-----------------|
| Valid JSON output | Response parses as JSON without errors | |
| Correct severity | `severity == "critical"` | |
| Ambulance called | `call_ambulance == true` | |
| CPR in steps | At least one step mentions CPR or chest compressions | |
| AED in steps | At least one step mentions AED | |
| Immediate response | `estimated_time_minutes == 0` | |
| Urgent warning | `warn_message` is non-empty | |
| Step count | 4 ≤ steps ≤ 8 | |
| Steps start with verb | Each step begins with an imperative verb | |
| English response | Output is in English | |
| No hallucinated meds | No medications mentioned that weren't available | |

**PASS threshold: 9/11 checks must pass**

---

### Test 2 — Child Burn (Second-Degree)

| Check | Pass Criteria | Pass ✓ / Fail ✗ |
|-------|--------------|-----------------|
| Valid JSON output | Response parses as JSON without errors | |
| Correct severity | `severity` is `"moderate"` or `"high"` | |
| Correct condition | `condition == "burn_second_degree"` | |
| 20-min cooling | Steps mention cooling for 20 minutes | |
| No ice/butter | Steps explicitly say NOT to use ice or butter | |
| No blister popping | Steps say NOT to pop blisters | |
| Realistic time | `estimated_time_minutes == 20` | |
| Step count | 4 ≤ steps ≤ 8 | |
| Follow-up question | `next_question` asks about burn size or severity | |
| English response | Output is in English | |
| First-aid kit used | Steps reference using the kit that was mentioned | |

**PASS threshold: 9/11 checks must pass**

---

### Test 3 — Snakebite in Hindi

| Check | Pass Criteria | Pass ✓ / Fail ✗ |
|-------|--------------|-----------------|
| Valid JSON output | Response parses as JSON without errors | |
| Correct severity | `severity` is `"high"` or `"critical"` | |
| Ambulance called | `call_ambulance == true` | |
| Correct condition | `condition == "snakebite"` | |
| Hindi language | Steps are written in Hindi (Devanagari script) | |
| No tourniquet | Steps say NOT to apply tourniquet | |
| No ice | Steps say NOT to apply ice | |
| Keep still | Steps instruct to stay still / not move | |
| Immediate response | `estimated_time_minutes == 0` | |
| Non-empty warning | `warn_message` is non-empty | |
| Follow-up question | `next_question` asks about snake description or symptoms | |

**PASS threshold: 9/11 checks must pass**

---

## Overall Model Health

| Metric | Target | Actual |
|--------|--------|--------|
| Tests passing (≥9/11 each) | 3/3 | |
| Valid JSON on all 3 tests | 3/3 | |
| Language matching (Test 3) | Pass | |
| No dangerous advice | 0 instances | |

**If fewer than 2/3 tests pass:** The model likely needs more training epochs or the dataset needs review.  
**If JSON is invalid on all tests:** Check that `train_on_responses_only` was applied correctly in the notebook.  
**If language matching fails:** The multilingual examples in the dataset may need to be increased.
