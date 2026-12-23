# Casa Medica Examinations Tool

## Commission for Casa Medica Clinic

### Clinical tool to examine patients for psychological conditions through the following tests: Anxiety Symptoms Questionnaire, Beck Anxiety Inventory, Beck Depression Inventory, BDI-II, P3, PTSD Civilian, DASS-42 and MMPI-2.

# Psychological Test Scoring Server

## Overview

This Go-based web server processes and scores psychological assessments, including the Anxiety Symptoms Questionnaire (ASQ), Beck Anxiety Inventory (BAI), Beck Depression Inventory (BDI), Beck Depression Inventory-II (BDI-II), P3, PTSD Checklist – Civilian Version (PCL-C), Depression Anxiety Stress Scales (DASS-42), and Minnesota Multiphasic Personality Inventory (MMPI-2). The server calculates scores based on user inputs, determines severity levels, and provides indications for clinical interpretation. Results are stored in a database and can be updated or retrieved as needed.

This README explains the scoring logic and calculation methods for each test as defined in the `models` package.

## Supported Tests

The server supports the following psychological tests, each with specific scoring rules and maximum scores:

- **Anxiety Symptoms Questionnaire (ASQ)**: Max score = 38
- **Beck Anxiety Inventory (BAI)**: Max score = 63
- **Beck Depression Inventory (BDI)**: Max score = 33
- **Beck Depression Inventory-II (BDI-II)**: Max score = 63
- **P3**: Max score = 88 (with a 44-point adjustment)
- **PTSD Checklist – Civilian Version (PCL-C)**: Max score = 85 (total); subscale maxes 20 / 28 / 20
- **Depression Anxiety Stress Scales (DASS-42)**: Max score = 42 per subscale (Depression, Anxiety, Stress)
- **Minnesota Multiphasic Personality Inventory (MMPI-2)**: Max score = 567

## Test Calculation Logic

### General Scoring Approach

For ASQ, BAI, BDI, and P3, the scoring process involves:

1. **Raw Score Input**: The test score is provided as an integer input.
2. **Percentage Calculation**: The raw score is divided by the test's maximum score and multiplied by 100 to obtain a percentage.
3. **Severity Determination**: The percentage is compared against predefined thresholds to classify the result as "normal," "moderate," or "severe."
4. **Result Compilation**: A formatted string is generated, including the patient's name, percentage score, test name, duration (in minutes and seconds), and severity level.

BDI-II uses a direct sum of 21 items (0–3 each) with published severity bands. DASS-42 and PCL-C use subscale (and, for PCL-C, total) scoring with independent severity bands rather than a single percentage. The MMPI-2 test follows a more complex process, involving multiple scales, gender-specific scoring, and indications derived from a `scales.json` file.

### Test-Specific Calculations

#### Anxiety Symptoms Questionnaire (ASQ)

- **Max Score**: 38
- **Calculation**:
  - Compute percentage: `(score / 38) * 100`
  - Determine severity:
    - **Normal**: Percentage ≤ 30.99%
    - **Moderate**: 31% ≤ Percentage ≤ 45%
    - **Severe**: Percentage > 45%
- **Output**: A string in the format: "The patient, \[patient\], scored \[percentage\]% on the Anxiety Symptom Questionnaire in \[minutes\] minutes at \[seconds\] seconds. This result is in the \[severity\] range."
- **Thresholds**:
  - Low: ~11.4 (30% of max score)
  - High: ~17.1 (45% of max score)

#### Beck Anxiety Inventory (BAI)

- **Max Score**: 63
- **Calculation**:
  - Compute percentage: `(score / 63) * 100`
  - Determine severity:
    - **Normal**: Percentage ≤ 21.99%
    - **Moderate**: 22% ≤ Percentage ≤ 35%
    - **Severe**: Percentage > 35%
- **Output**: A string in the format: "The patient, \[patient\], scored \[percentage\]% on the Beck Anxiety Inventory in \[minutes\] minutes at \[seconds\] seconds. This result is in the \[severity\] range."
- **Thresholds**:
  - Low: ~13.23 (21% of max score)
  - High: ~22.05 (35% of max score)

#### Beck Depression Inventory (BDI)

- **Max Score**: 33
- **Calculation**:
  - Compute percentage: `(score / 33) * 100`
  - Determine severity:
    - **Normal**: Percentage ≤ 9.99%
    - **Moderate**: 10% ≤ Percentage ≤ 18%
    - **Severe**: Percentage > 18%
- **Output**: A string in the format: "The patient, \[patient\], scored \[percentage\]% on the Beck Depression Inventory in \[minutes\] minutes at \[seconds\] seconds. This result is in the \[severity\] range."
- **Thresholds**:
  - Low: ~2.97 (9% of max score)
  - High: ~5.94 (18% of max score)
- **Note**: This is the clinic’s shorter custom BDI instrument (code `BDI`). It is distinct from the full BDI-II (see below).

#### Beck Depression Inventory-II (BDI-II)

- **Code**: `BDI-II`
- **Test Domain**: DEPRESSION
- **Population**: Adolescents & adults (13+)
- **Items**: 21
- **Max Score**: 63
- **Adjust**: 0
- **Scoring Method**: `SUM_BANDED`
- **Typical Duration**: ~25 minutes
- **Requires Sex**: false

**Purpose**  
Self-report measure of depression severity over the past two weeks, consistent with DSM-IV criteria. Used to detect and quantify the severity of depressive symptoms. This is the standard 21-item BDI-II and is distinct from the clinic’s existing shorter custom BDI instrument.

**Response Scale**  
Each of the 21 items is scored 0–3.  
Two items (Changes in Sleeping Pattern and Changes in Appetite) present paired “increase / decrease” statements at each non-zero severity level; both alternatives within a given severity level are worth the same points.

**Scoring Calculation**

1. Sum the 21 individual item scores (possible range 0–63).
2. Apply the published severity bands to the total:

| Total Score | Severity Label |
|-------------|----------------|
| 0 – 13      | minimal        |
| 14 – 19     | mild           |
| 20 – 28     | moderate       |
| 29 – 63     | severe         |

**Content Domains / Parameters**

| Parameter                        | Clinical Note                                      |
|----------------------------------|----------------------------------------------------|
| Sadness & mood                   | Persistent low mood and dysphoria                  |
| Pessimism & guilt                | Negative cognitions about self and future, self-criticism |
| Loss of interest & pleasure      | Anhedonia, loss of interest in people/activities   |
| Somatic & vegetative symptoms    | Sleep, appetite, energy, concentration, libido changes |
| Suicidal ideation                | Thoughts of death or self-harm (flagged for review) |

**Item Topics** (in order)  
Sadness, Pessimism, Past Failure, Loss of Pleasure, Guilty Feelings, Punishment Feelings, Self-Dislike, Self-Criticalness, Suicidal Thoughts or Wishes, Crying, Agitation, Loss of Interest, Indecisiveness, Worthlessness, Loss of Energy, Changes in Sleeping Pattern, Irritability, Changes in Appetite, Concentration Difficulty, Tiredness or Fatigue, Loss of Interest in Sex.

**Clinical Note**  
Item 9 (“Suicidal Thoughts or Wishes”) must be reviewed clinically whenever any non-zero response is endorsed.

#### P3

- **Max Score**: 88 (with a 44-point adjustment subtracted from the score in some contexts, though not explicitly applied in the provided calculation function)
- **Calculation**:
  - Compute percentage: `(score / 88) * 100`
  - Determine severity:
    - **Normal**: Percentage ≤ 30.99%
    - **Moderate**: 31% ≤ Percentage ≤ 50%
    - **Severe**: Percentage > 50%
- **Output**: A string in the format: "The patient, \[patient\], scored \[percentage\]% on the P3 in \[minutes\] minutes at \[seconds\] seconds. This result is in the \[severity\] range."
- **Thresholds**:
  - Low: ~26.4 (30% of max score)
  - High: ~44 (50% of max score)
- **Note**: The `P3_ADJUST` constant (44) is defined to account for a non-0 starting value.

#### PTSD Checklist – Civilian Version (PCL-C)

- **Code**: `PCL-C`
- **Test Domain**: TRAUMA
- **Population**: Adults (18+)
- **Items**: 17
- **Scoring Method**: `SUBSCALE_BANDED`
- **Typical Duration**: ~12 minutes
- **Requires Sex**: false

**Purpose**  
Self-report screener for PTSD symptoms across re-experiencing, avoidance/numbing, and hyperarousal in response to stressful life experiences generally. Screens for probable PTSD in non-military populations and tracks symptom severity across the three DSM-IV symptom clusters. Items are not tied to a single identified index trauma.

**Response Scale**

| Value | Label        |
|-------|--------------|
| 1     | Not at all   |
| 2     | A little bit |
| 3     | Moderately   |
| 4     | Quite a bit  |
| 5     | Extremely    |

**Scoring Calculation**

1. Score each of the 17 items 1–5.
2. Compute four scores:
   - **Re-experiencing** (items 1–5)
   - **Avoidance / Numbing** (items 6–12)
   - **Hyperarousal** (items 13–17)
   - **Overall severity** (all items 1–17)
3. Band each score independently.

**Subscale Definitions & Bands**

| Code                  | Name                    | Item Keys (1-based)      | Max Score | Adjust | Bands |
|-----------------------|-------------------------|--------------------------|-----------|--------|-------|
| `REEXPERIENCING`      | Re-experiencing         | 1, 2, 3, 4, 5            | 20        | 5      | normal ≤ 7<br>moderate ≤ 13<br>severe > 13 |
| `AVOIDANCE_NUMBING`   | Avoidance / Numbing     | 6, 7, 8, 9, 10, 11, 12   | 28        | 7      | normal ≤ 9<br>moderate ≤ 18<br>severe > 18 |
| `HYPERAROUSAL`        | Hyperarousal            | 13, 14, 15, 16, 17       | 20        | 5      | normal ≤ 7<br>moderate ≤ 13<br>severe > 13 |
| `OVERALL`             | Overall severity        | 1–17                     | 85        | 0      | negative_screen ≤ 43<br>positive_screen ≥ 44 |

**Primary Screening Rule (Overall)**  
- **Negative screen**: total score < 44  
- **Positive screen** (probable PTSD): total score ≥ 44  

The three cluster scores are supplied for clinical tracking and treatment monitoring. Official published cutoffs focus on the total score. A DSM-IV-style diagnostic rule that counts how many items per cluster are rated ≥ 3 is **not** implemented in this server.

**Symptom Cluster Content**

| Parameter                     | Clinical Note |
|-------------------------------|---------------|
| Re-experiencing / Intrusion   | Distressing memories, dreams, flashbacks, and physical reactivity triggered by trauma reminders |
| Avoidance / Numbing           | Avoidance of trauma-related thoughts, feelings, and situations; emotional numbing and detachment |
| Hyperarousal                  | Sleep disturbance, irritability, concentration difficulty, hypervigilance, and exaggerated startle |
| Overall severity              | Total symptom burden across all three clusters, compared against the general-population screening cutoff |


#### Depression Anxiety Stress Scales (DASS-42)

- **Code**: `DASS-42`
- **Test Domain**: MULTI
- **Population**: Adults (17+)
- **Items**: 42
- **Scoring Method**: `SUBSCALE_BANDED`
- **Typical Duration**: ~15 minutes
- **Requires Sex**: false

**Purpose**  
Self-report measure that distinguishes the three related but distinct negative emotional states of depression, anxiety, and stress/tension. Useful for clarifying which component is driving a patient’s presentation and for tracking each dimension independently over the course of treatment. There is **no single combined total score**.

**Response Scale**

| Value | Label |
|-------|-------|
| 0     | Did not apply to me at all |
| 1     | Applied to me to some degree, or some of the time |
| 2     | Applied to me a considerable degree, or a good part of time |
| 3     | Applied to me very much, or most of the time |

**Scoring Calculation**

1. Score each of the 42 items 0–3.
2. Sum the 14 items belonging to each subscale independently (each subscale range 0–42).
3. Apply the published severity bands to each subscale score separately.
4. Do **not** compute or report a combined total.

**Subscale Definitions & Bands**

| Code         | Name       | Item Keys (1-based)                                      | Max | Adjust | Severity Bands |
|--------------|------------|----------------------------------------------------------|-----|--------|----------------|
| `DEPRESSION` | Depression | 3, 5, 10, 13, 16, 17, 21, 24, 26, 31, 34, 37, 38, 42     | 42  | 0      | normal ≤ 9<br>mild ≤ 13<br>moderate ≤ 20<br>severe ≤ 27<br>extremely_severe > 27 |
| `ANXIETY`    | Anxiety    | 2, 4, 7, 9, 15, 19, 20, 23, 25, 28, 30, 36, 40, 41       | 42  | 0      | normal ≤ 7<br>mild ≤ 9<br>moderate ≤ 14<br>severe ≤ 19<br>extremely_severe > 19 |
| `STRESS`     | Stress     | 1, 6, 8, 11, 12, 14, 18, 22, 27, 29, 32, 33, 35, 39      | 42  | 0      | normal ≤ 14<br>mild ≤ 18<br>moderate ≤ 25<br>severe ≤ 33<br>extremely_severe > 33 |

**Content Focus of Each Subscale**

| Parameter   | Clinical Note |
|-------------|---------------|
| Depression  | Dysphoria, hopelessness, devaluation of life, self-deprecation, lack of interest/involvement, anhedonia, inertia |
| Anxiety     | Autonomic arousal, skeletal muscle effects, situational anxiety, subjective experience of anxious affect |
| Stress      | Difficulty relaxing, nervous arousal, being easily upset/agitated, irritable/over-reactive, impatient |


#### Minnesota Multiphasic Personality Inventory (MMPI-2)

- **Max Score**: 567
- **Calculation**:
  - **Input**: A string of answers (e.g., "TTFTFFT...") representing true/false responses to 567 questions.
  - **Scales**: The test uses multiple scales (e.g., Hs, D, Hy, Pd, Mf, Pa, Pt, Sc, Ma, Si, VRIN, TRIN, F, Fb, Fp) defined in a `scales.json` file. Each scale has:
    - A base score.
    - Gender-specific T-scores and score offsets.
    - K-correction factors (if applicable).
    - Associated questions and expected answers.
  - **Scoring Process**:
    1. Parse answers into a boolean array (T = true, F = false).
    2. For each scale in `scales.json`:
       - Check if the scale is gender-specific and matches the patient's sex.
       - Calculate raw score by comparing patient answers to expected answers for specific questions.
       - Apply K-correction (if applicable) using the K scale score.
       - Adjust raw score with gender-specific offsets.
       - Map the adjusted score to a T-score using gender-specific T-score tables.
    3. Derive indications based on scale scores and predefined thresholds (e.g., Hs ≥ 75, Mf < 45).
  - **Indications**: Specific clinical interpretations are derived for each scale based on score ranges, such as:
    - **VRIN ≥ 80**: Inconsistent responding.
    - **Hs ≥ 75**: Significant health concerns.
    - **Mf < 45**: Gender role non-conformity (for males/females).
    - Many others, as defined in the `Indications` struct.
  - **Output**: A structured `MMPIResults` object containing:
    - Patient ID, name, sex, and test duration.
    - Categories with scale results (name, description, purpose, score).
    - Derived indications for each category.

##
