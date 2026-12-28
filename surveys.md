# Survey questions and disclosure labels

This page lists the questions used in both studies of our CHI 2027 paper, *Helping Clinicians Empathize or Empathizing for Them? Testing Clinician-AI Divisions of Labour in Patient Message Replies*, and the labels shown to readers in Study 2. The variable names are the ones used in our analysis.

- [Study 1: clinicians](#study-1-clinicians)
- [Study 2: people living with chronic pain](#study-2-people-living-with-chronic-pain)
- [Disclosure labels in Study 2](#disclosure-labels-in-study-2)

**The four conditions:** A Baseline (unaided), B Rewrite-only (Tune), C Reflect-only (reflection cards), D Full system (both).

**Not included here:** consent forms, eligibility and background questions, and attention checks.

---

## Study 1: clinicians

Twenty-four clinicians answered these questions after each condition.

**Response scales (7 points)**
- Workload questions: Very low (1) to Very high (7)
- All other rated questions: Strongly disagree (1) to Strongly agree (7)

**Scoring:** each main measure is the unweighted average of its questions.

### Main measures (preregistered)

**Authenticity** (all conditions)

| Variable | Question |
|---|---|
| `expressed_intended_message` | The response I submitted expressed what I wanted to say to this patient. |
| `accountability_comfort` | I would feel comfortable being accountable for this response as my own. |

**Felt empathy support** (all conditions). "Condition X" was the condition just completed.

| Variable | Question |
|---|---|
| `affective_empathy` | The setting in Condition X helped me feel what the patient was feeling. |
| `cognitive_empathy` | The setting in Condition X helped me understand what the patient was thinking and feeling. |
| `action_motivation` | The setting in Condition X motivated me to take action to improve the patient's situation. |

**Clinician workload** (all conditions), adapted from the NASA-TLX. Higher scores mean more workload.

| Variable | Question |
|---|---|
| `mental_demand` | How mentally demanding was producing this response? |
| `time_pressure` | How hurried or rushed did you feel while producing this response? |
| `effort_required` | How hard did you have to work to produce this response? |
| `frustration_stress` | How discouraged, irritated, or stressed did you feel while producing this response? |

### Additional questions (exploratory)

**Response quality**

| Variable | Question | Conditions |
|---|---|---|
| `response_appropriate` | The response I submitted was appropriate for this particular patient. | All |
| `emotional_concerns_addressed` | The response I submitted addressed the patient's emotional concerns well. | All |
| `clinical_safety_confidence` | I'm confident the response I submitted was clinically appropriate and safe to send. | All |

**The approach**

| Variable | Question | Conditions |
|---|---|---|
| `overall_usefulness` | Overall, this approach was useful for patient communication. | B, C, D |
| `better_than_alone` | This approach helped me produce a better response than I would have produced alone. | B, C, D |
| `ease_of_use` | This approach was easy to use. | B, C, D |
| `support_clarity` | It was clear how to use the support this approach provided. | B, C, D |
| `trust_in_support` | I trusted the support this approach provided. | B, C, D |
| `willingness_to_use` | I would be willing to use this approach for patient messages in my practice. | B, C, D |
| `ai_output_own_voice` | The response the AI produced still felt like it was in my own voice. | B, D |
| `override_clarity` | It was clear how to change or override what the AI produced. | B, D |
| `empathy_adjustability` | I could adjust the empathy of the response to suit this patient. | B, D |
| `empathy_adjustment_fit` | The empathy adjustments produced the kind of response I intended. | B, D |
| `prompts_notice_emotional_state` | The prompts helped me notice things about the patient's emotional state I might have missed. | C, D |
| `prompts_increase_empathic_expression` | The prompts led me to express empathy I might not have otherwise. | C, D |

**The task** (used to check that the conditions worked as intended)

| Variable | Question | Conditions |
|---|---|---|
| `ai_did_most_writing` | The AI did most of the writing in this task. | B, D |
| `reflection_on_own_wording` | The AI prompted me to reflect on my own wording. | B, C, D |

**Open-ended question** (optional)

| Variable | Question | Conditions |
|---|---|---|
| `open_ended_feedback` | Anything you'd change about this approach, or anything that concerned you? | All |

---

## Study 2: people living with chronic pain

Four hundred people living with chronic pain each read four patient messages and one reply to each. Half saw only the reply (blind group). Half also saw a label saying how it was written (disclosed group). They answered the questions below for each reply, except where noted.

**Response scale (7 points):** Strongly disagree to Strongly agree. AI involvement used its own scale, shown below.

**Scoring:** each measure is the unweighted average of its questions, after reversing the two marked *reversed*. `[name]` was replaced with the patient's name.

**Perceived empathy**

| Variable | Question |
|---|---|
| `emp_understood` | The reply shows the provider understood what [name] was going through. |
| `emp_cares` | The reply conveys that the provider cares about [name]. |
| `emp_validates` | The reply validates [name]'s concerns and feelings. |
| `emp_compassionate` | The provider seems compassionate in this reply. |
| `emp_heard` | Reading this reply, [name] would feel heard. |
| `emp_perspective` | The provider seems to see the situation from [name]'s point of view. |
| `emp_feels_with` | The provider seems to feel what [name] is feeling. |

**Perceived authenticity**

| Variable | Question |
|---|---|
| `auth_genuine` | The reply feels genuine. |
| `auth_personal` | The reply feels like it comes from this provider personally. |
| `auth_template` *(reversed)* | The reply feels like a copy-paste template. |

**Perceived effort**

| Variable | Question |
|---|---|
| `eff_thought` | The provider put thought into this reply. |
| `eff_effort` | The provider invested effort in responding to this message. |
| `eff_rushed` *(reversed)* | The reply feels rushed. |

**AI involvement and suspicion**

| Variable | Question | Answers | Who and when |
|---|---|---|---|
| `ai_involvement` | How much do you think AI was involved in writing this reply? | Not at all (1) to Entirely (7) | Disclosed group: after each reply. Blind group: at the end, with each reply shown again. |
| `ai_suspicion` | While rating, did you suspect that AI might have been involved in any of the replies? | Yes / No / Unsure | Blind group only, at the end |

---

## Disclosure labels in Study 2

The disclosed group saw one of these labels above each reply. Each label is a true account of how the reply was written.

| Condition | Label |
|---|---|
| **A** Baseline | This reply was written by the clinician without AI assistance. |
| **B** Rewrite-only | The clinician wrote a draft; an AI tool adjusted its empathic wording; the clinician approved the final reply. |
| **C** Reflect-only | An AI tool showed the clinician reflection prompts about the patient's feelings; the clinician wrote every word of the reply. |
| **D** Full system | An AI tool showed the clinician reflection prompts about the patient's feelings; the clinician wrote a draft; an AI tool adjusted its empathic wording; the clinician approved the final reply. |

---

If you use these questions, please [cite our paper](README.md#how-to-cite). They are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
