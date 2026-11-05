# CDM Survey Sub-group Meeting Notes: OHDSI Global Symposium Workshop

* **Date:** 2026-10-22
* **Time:** 1:00 PM (Duration: 4h 00m)
* **Location:** OHDSI Global Symposium 2026 Workshop
* **Attendees:** Nicole Gerlanc, Stephanie Hong, Renske Los, Aniek Markus, Alexander Davydov, Piper Ranallo, Michelle Hudson, Eric Williams, Craig Mayer, Mario Lawes, Cynthia Sung, Sofia Bazakou, Ela Najafi, Robert Miller, Shawn Dolley, and Global Symposium Workshop Participants
* **Recording:** https://youtu.be/iFRY7X0GVMg


Slides: [OHDSI Global CDM survey WG october 2026.pdf](https://github.com/user-attachments/files/34444999/OHDSI.Global.CDM.survey.WG.october.2026.pdf)

---

## Agenda
1. **Survey Best Practices: How We Got Here** (Nicole Gerlanc) – 20 min
2. **Use Case Presentation:** Retinal Imaging Mapping: Observation and Procedure_Occurrence Dual Mapping (Stephanie Hong – AI-READI) – 10 min
3. **Implementing SAI in OMOP Structure & Vocabulary** (Renske Los, Aniek Markus, Alexander Davydov) – 60 min
   * *Structure & Linkage:* `VISIT_OCCURRENCE` framework, parent panel records, and completeness tracking
   * *Vocabulary Principles:* Entity-Attribute-Value (EAV), pre- vs. post-coordination, and SDO submission pipelines
4. **Finalizing Best Practices Recommendations & Open Issue Discussion** – 30 min

---

## Discussion

### 1. Survey Best Practices: How We Got Here (Presentation by Nicole Gerlanc)
* **Sub-group Milestones & Scope:**
  * Nicole Gerlanc opened the workshop by reviewing the sub-group's progress since its January 2024 inception: 43 meetings, 26 active participants across 7 countries, representing industry, academia, and government across 4 OHDSI working groups.
  * The current proposal (Version 2.0) spans 45 pages and has incorporated 202 community comments. The sub-group is on track to submit final best practices recommendations to the OHDSI Steering Committee by December 30, 2026.
* **Classification Framework for Standardized Assessment Instruments (SAIs):**
  * Defined an **SAI** as any published, named protocol for obtaining and recording a standard set of observations comparable over time and across individuals.
  * Established a two-class taxonomy for data representation:
    * **Standardized Data Collection Instruments (SDCIs):** Collect direct observations of manifest variables (e.g., exposures, demographics, behavior, SDOH screeners such as NIH Connect). Stored primarily as Question-Answer (Q-A) pairs in the `OBSERVATION` table. When positive responses yield derivable clinical facts (e.g., self-reported asthma), **Dual Representation** writes a derived row to a clinical domain table (`CONDITION_OCCURRENCE`, `DRUG_EXPOSURE`, etc.) linked via `FACT_RELATIONSHIP`.
    * **Psychometrically Validated Instruments (PVIs):** Measure latent constructs via established validation algorithms (e.g., PHQ-9, MoCA, FARS, PROMIS). The primary analytic unit is the validated score, stored in the `MEASUREMENT` table like a laboratory result. Item-level Q-A pairs remain in `OBSERVATION`.

### 2. Use Case: Retinal Imaging Dual Mapping (Presentation by Stephanie Hong - AI-READI)
* **AI-READI Consortium Scope:** Stephanie Hong presented work from the NIH Bridge2AI AI-READI project (award 1OT2OD032644), which collected multimodal data for 4,046 Type 2 Diabetes participants across 47 survey instruments, including 44 retinal imaging question rows (22 OD right eye, 22 OS left eye).
* **Devices & Imaging Modalities:** Covers OptoMed (CFP), Eidon (UWF CFP, IR, FAF), Spectralis (OCT, OCTA), Cirrus (OCT, OCTA), Maestro2 (OCT, OCTA), Triton (OCT, OCTA), and FLIO scans.
* **Dual Mapping Framework (v1.7 Release):**
  * **Every Q-A response (Yes or No)** writes an `OBSERVATION` row: `observation_concept_id` = specific scan custom concept (e.g., `2005200297`), `value_as_concept_id` = `45877994` (Yes) / `45878245` (No), and `qualifier_concept_id` = `45876703` (Right eye) / `45883829` (Left eye). This preserves source questionnaire structure and explicitly records unperformed scans.
  * **Affirmative ("Yes") responses ALSO write a `PROCEDURE_OCCURRENCE` row:** Uses standard SNOMED or CPT4 procedure concepts (e.g., SNOMED `1073298` "OCT of posterior segment of eye" or CPT4 `745759` "OCT incl. OCT angiography"), with `modifier_concept_id` = CPT4 modifier RT (`45888271`) / LT (`45888270`). `procedure_source_concept_id` links back to the custom scan concept.
  * This dual mapping allows standard OHDSI tools to query imaging procedures immediately while preparing data for future DICOM image file linkage via the OMOP Medical Imaging extension (`IMAGE_OCCURRENCE`).

### 3. Implementing SAI in OMOP Structure & Vocabulary (Aniek Markus, Renske Los, Alexander Davydov)
* **Structural Core via `VISIT_OCCURRENCE` Linkage:**
  * Aniek Markus and Renske Los detailed the structural model where each initiated survey administration creates a unique `VISIT_OCCURRENCE` record (`visit_concept_id` = Telehealth / `722455` or "Survey administration", `visit_type_concept_id` = `32883` "Survey").
  * `visit_start_date` captures the send-out or initiation date. All associated survey elements link to this `visit_occurrence_id`:
    * *Survey Initiation:* An `OBSERVATION` row (`observation_concept_id` = "Survey initiated", `value_as_concept_id` = instrument concept ID).
    * *Item Q-A Pairs:* Stored in `OBSERVATION`.
    * *Composite Scores & Subscales:* Stored in `MEASUREMENT`.
* **Data Recording vs. Analytical Derivation:**
  * *Record:* Initiation event, completion status, respondent type (patient, clinician, proxy, caregiver), and exact survey version.
  * *Derive:* Partial completion status, non-response rates, baseline vs. follow-up time points, and observation eras.
* **Flavors of Missingness & Skip Logic:**
  * Explicit responses (Yes, No, Unknown, Unwilling to answer, N/A) are recorded as valid Q-A rows in `OBSERVATION`.
  * Unanswered or skipped questions due to branching are **not inserted as blank rows**, keeping the `OBSERVATION` table lean. Skipped items are derived analytically using instrument structure metadata.
* **ATLAS Cohort Construction:**
  * Demonstrated cohort entry criteria in ATLAS for "Survey Sent" vs. "Survey Responded/Started" using `VISIT_OCCURRENCE` and `OBSERVATION` criteria.

### 4. Open Issue Discussion & Consensus Building
* **Five Core Open Issues Evaluated:**
  1. *Derivation of Clinical Facts (Dual Representation):* Debated whether survey responses should automatically write condition records. Concerns over clinical validity and data duplication were balanced against the necessity of making survey-derived diagnoses queryable in standard OHDSI tools.
  2. *Temporality & Observation Eras:* Questions with lookback periods (e.g., "in the past 7 days") lose temporal resolution if indexed only by survey completion date. Proposed deriving "Observation Eras" (analogous to Drug Eras).
  3. *Cross-Instrument Harmonization:* Standard underlying constructs (e.g., sleep disturbance across EORTC and PHQ-9) should supplement, but never replace, exact question wording.
  4. *Pre- vs. Post-Coordination:* Reaffirmed post-coordination as default while addressing vocabulary pipeline bottlenecks.
  5. *Instrument Metadata Placement:* Confirmed storing instrument metadata on a single parent panel administration record rather than repeating across item rows.
* **Pragmatic Implementation Strategy:**
  * The group agreed to prioritize "low-hanging fruit" by selecting 3–5 benchmark surveys (e.g., Connect for Cancer Prevention study, AI-READI vision forms, PHQ-9/EQ-5D) to validate the structural conventions before attempting global deployment.
  * Clarified the distinction between digital survey send-outs (where a dedicated `VISIT_OCCURRENCE` is created) versus clinic encounter-based assessments.

---

## Action Items
* **Slide & Pre-read Distribution:** Nicole Gerlanc to distribute the workshop slide deck and meeting summary to all participants via email prior to the upcoming Tuesday meeting.
* **Status Summary of Open Issues:** Nicole Gerlanc, Aniek Markus, Renske Los, Alexander Davydov, and Piper Ranallo will compile a status report capturing current community consensus across the 5 core open issues.
* **Benchmark Survey Selection:** Select 3–5 widely used benchmark surveys (including Connect study and AI-READI forms) to test and refine the `VISIT_OCCURRENCE` linkage and Dual Representation pipeline.
* **Steering Committee Proposal Finalization:** Incorporate workshop feedback into Proposal Version 3.0 for submission to the OHDSI Steering Committee by December 30, 2026.
