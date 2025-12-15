**Date:** 2025-12-09

**Attendees:** Michelle Hudson, Alexander Davydov, Ben Hamlin, Diane Corey, Nicole Gerlanc, Tamara Litwin, Craig Mayer, Katie O'Brien, Piper Ranallo, Yangmei Li, Stephanie Hong, Xuelu Liu, Katie O'Brien

[Recording](https://www.youtube.com/watch?v=1ZWC7olwih8)
---

## Agenda

1.  Meeting time and frequency will stay as they are for 2026 with additional meetings as needed.  
2.  Introduction and Use Case Checklist
3.  Use Case Review: Fredericks Ataxia Rating Scale (FARS)
4.  Discussion: Vocabulary, Q/A Triplets, and Modeling Challenges
5.  Priorities for 2026

## Discussion

**Introduction and Use Case Survey Checklist**

Nicole Gerlanc began the meeting by emphasizing the goal of using specific use cases to drive the development of [Use Case Survey Checklist](https://github.com/OHDSI/CdmSurveySubWg/wiki/Use-Case-Survey-Checklist) of necessary information derived from use cases:

*   **Instrument Type:** Custom, standardized/validated (not psychometrically scored), or psychometrically validated (relying on scores).
*   **Mapping Type:** Facts, question-answer pairs, or triplets (question applied to a condition/procedure/intervention, and the answer).
*   **Metadata Considerations:** Who completed the survey (self-reported, clinician-reported), provenance, survey name, and information regarding "flavors of null".
*   **Analytic Goals:** Why the data needs to be in OMOP (e.g., using Odyssey tools, harmonization with other studies, or internal study harmonization).

Ben Hamlin inquired if the group planned to offer guidance on transitioning away from current practices using pre-coordinated ICD, SNOMED, and HICF codes. Nicole responded that the group currently only collects references and ETLs showing what others have done, and no vetting has occurred. She stressed that collaboration with the Vocabulary, CDM, and THEMIS groups is necessary to establish protocols for approval and adoption.

**Use Case Review: Fredericks Ataxia Rating Scale (FARS)** 

Diane Corey presented a [use case on FARS](https://github.com/OHDSI/CdmSurveySubWg/wiki/Diane-Corey-OMOP-mapping-use-case), a copyrighted, validated COA (Clinical Outcome Assessment), which was her group's initial OMOP mapping project, performed with Odysseus.

*   **Mapping Strategy:** They used LOINC for some questions and answers, but a large portion required custom concepts. They utilized a panel to ensure all concepts were grouped as originating from the same survey.
*   **Vocabulary Integration:** After the initial OMOP mapping, Odysseus submitted CDISC control terminology into OMOP vocabularies.
*   **Historical Context:** Alexander Davydov commented that approaches to vocabulary integration have changed over time. Early attempts, like the PPI vocabulary, resulted in standards with mixed standard/non-standard and pre-coordinated concepts. The current goal has shifted toward mapping the pre-coordinated question and answer to a meaningful clinical fact (condition or procedure). This shift acknowledged the difficulty in reliable mapping because the same information can be asked in many different ways.

**Discussion: Vocabulary, Triplets, and Modeling Challenges**

*   **SDOH Data and Negative Phrasing:** Stephanie Hong shared N3C experience mapping Social Determinants of Health (SDOH) data. For instruments from the Gravity Project and Prepare, the **combination of the question and answer** is crucial, especially because negative versus positive phrasing (e.g., "Do you not have enough money..." vs. "Do you have enough money...") completely changes the interpretation. N3C is publishing concept sets for food insecurity, housing insecurity, and transportation to provide a reference standard. Stephanie will share when it's finalized.
*   **Tracking Reassessment:** Ben Hamlin stressed that tracking the specific name/value pairing is vital for longitudinal reassessment (e.g., annual assessments) to ensure changes in response are tied to the same specific question asked previously.
*   **LOINC Updates and Collaboration:** Piper Ranallo reported that LOINC is reworking its survey semantic model to potentially allow specific questions to be disconnected from proprietary instruments, even without full copyright permission.
    *   Piper suggested inviting Stan and Isa from LOINC to a future call to explain their new semantic model and allow the group to share challenges in using LOINC.
    *   Piper proposed forming a small team, potentially including Ben Hamlin, to compile spreadsheets in the LOINC format to request needed content for assessment instruments, especially in psychiatry. Ben agreed to assist with LOINC submissions.
    *   Piper noted that different assessment instruments might use the same question but utilize a different "value set" (Likert responses), requiring a separate, specific code for the answer based on the answer list.
*   **Duplication and OMOP Model:** Nicole Gerlanc voiced concern that wide submission of surveys could lead to excessive duplication (e.g., 52 versions of an essentially generic question). Alexander Davydov emphasized that while LOINC can solve the *content* problem, it cannot solve the *model* problem within OMOP, noting that if LOINC’s model becomes too complex, the average OMOP user may not adopt those attributes.
*   **Triplet Mapping and Interpretation:** Piper Ranallo asserted that standard clinical terminologies like LOINC and SNOMED focus on discrete elements and will never include the crucial **interpretation** piece. She advocated that the group needs to create an **OMOP-specific model for assessments** (including a separate OMOP survey vocabulary and CDM component) designed specifically to meet the use case of pooling survey data. Ben Hamlin reiterated that the interpretation piece is the most critical missing element and suggested Odyssey may need to adopt standard logical artifacts or patterns, like CQL, to handle the interpretation of triplets.
*   **Digital Quality Measure (dQM) Use Case (from chat discussion):** A use case involving the PHQ-9 (Patient Health Questionnaire 9) was discussed where the total score assesses depressive symptoms, but the response to PHQ Question 9 triggers a suicide assessment follow-up. LOINC is used to represent the question and the numeric value of the response (1, 2, or 3). A positive response on Question 9 automatically triggers the immediate deployment of the Columbia Suicide Severity Rating Scale (C-SSRS). It was clarified that dQMs differ from eCQMs because dQMs leverage mature interoperability standards to enable sharing of comprehensive patient data across networks.

**Priorities for 2026**

Nicole presented three [2026 priorities](https://github.com/OHDSI/CdmSurveySubWg/wiki/2026-Priorities) for the group:

1.  **Define Foundational Standards** for survey representation (e.g., conventions for facts vs. triplets, metadata capture).
2.  **Deal with Vocabulary Issues** (standardization, methodology for working with LOINC/SNOMED).
3.  **Disseminate** findings.

Diane Corey and Alexander Davydov agreed that **Priority 2 (Vocabulary)** should be addressed first, as external capabilities (LOINC) will inform internal modeling decisions. The next steps include deciding the order of objectives and reframing these priorities into actionable OKRs (Objectives and Key Results).

## Action Items

*   Nicole will post the meeting recording, the priority list, and Diane Corey's use case document to the site/wiki.
*   Meetings will be scheduled for the new year.
*   The next meeting will start by deciding the order of objectives and reframing the priorities into actionable OKRs.
*   Start conversations with the CDM Group and the Vocabulary group regarding specialized modeling for survey data.
*   Stephanie Hong will share the list of concept sets she is creating for SDOH data in the public domain.
*   The current draft of the landscape analysis paper will be shared with Ben Hamlin.