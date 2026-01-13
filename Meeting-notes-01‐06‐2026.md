## Date: 2026-01-06

Attendees: Michelle Hudson, Alexander Davydov, Diane Corey, Ela Najafi, Nicole Gerlanc, Montse Garcia-Closas, Katie O'Brien, Piper Ranallo, Craig Mayer, Renske Los

Video: [https://youtu.be/gkLtXrzkOu0](https://youtu.be/gkLtXrzkOu0)

---

## Agenda
1. New attendees
2. 2026 Proposal
3. Discussion Follow-up
4. 2026 OKRs

## Discussion

**New Attendees:** 
- Ela Najafi, based in Toronto, joined the group. She holds a Master of Health Informatics with a background in data science and machine learning, as well as a Ph.D. in Engineering. She expressed strong interest in participating in OHDSI and working on the terminology framework for assessments.

***

**2026 Proposal Timeline and Scope :** 

- Scope of Proposal: The proposal will focus on high-level methodology and best practices rather than specific mappings (e.g., which source field maps to which standard concept). It will also include a pipeline for adding new vocabularies not yet included as standard concepts in OHDSI.
- Nicole Gerlanc outlined a strategic timeline for establishing best practices to support moving survey data into the OMOP Common Data Model (CDM).
  - Initial Kick-off (End of January): A small working group representing various interests—Psychiatry (Piper), Vocabulary (Anna Astropolitz), and the Steering Committee (Christian)—will convene.
  - Drafting & Review (February – March): The proposal will be drafted in February and sent to the broader group for feedback in March.
  - Workshop (April): The proposal will be workshopped in person at the European Symposium.
  - Submission (May): Final submission to the OHDSI Steering Committee, with the goal of having approved practices in place by the end of 2026.

**Discussion on Standardized Assessment Instruments (SAIs)**

- The group discussed the nuances of what is often called "survey data," preferring the term Standardized Assessment Instruments (SAIs) or "Survey Plus".
- Categories of SAIs:
  - Surveys: Data where the primary importance is at the level of the individual question (e.g., "Has a doctor ever told you that you have cancer?").
  - Psychometric Assessments: Instruments designed to generate a score that categorizes risk (e.g., the Edinburgh Postpartum Depression Inventory).
- Current Gaps: Standard terminologies like LOINC and SNOMED capture questions and answer lists well, but they often lack the ability to capture the clinical interpretation or "finding" (e.g., mapping a "yes" answer to the specific clinical finding of "History of cancer").
- Negative Findings: Unlike clinical EHR data, which often assumes the absence of a record means the absence of a condition, survey data often requires preserving negative information (explicit "no" answers) as they can have meaningful interpretations.
- The group explored different mapping strategies using [Alexander's presentation](https://docs.google.com/presentation/d/12OU5g6r9V6orNaP1J-XXaqpeNbneRm4rboAQDoj6Xno/edit?slide=id.g2eac3b5fcf9_0_28#slide=id.g2eac3b5fcf9_0_28) as a baseline.
  - Alexander: examples of triplets: [https://docs.google.com/presentation/d/1HaOvWL7UAPZ69FyuNfgEdC2aO2T_K9R5OxJMZf5ioSc/edit?slide=id.g3890fcecde5_0_9#slide=id.g3890fcecde5_0_9](https://docs.google.com/presentation/d/1HaOvWL7UAPZ69FyuNfgEdC2aO2T_K9R5OxJMZf5ioSc/edit?slide=id.g3890fcecde5_0_9#slide=id.g3890fcecde5_0_9)
  - The "Swap" Challenge: Alexander noted that mapping a question-answer pair to a standard concept often involves a semantic shift where information from the source question moves to the target value field. This "swap" is not currently straightforward according to standard CDM field definitions.
  - Hierarchical Linked Questions: Craig Mayer highlighted the need to represent linked questions (loops), where one answer (e.g., having cancer) triggers a series of specific follow-up questions. Nicole noted that some existing architectures (Connect, All of Us) use hierarchical structures to manage this.
  - [https://clinicalarchitecture.com/informatics-lingo-pre-and-post-coordinated-terms/](https://clinicalarchitecture.com/informatics-lingo-pre-and-post-coordinated-terms/)
    - Pre-coordination: Combining multiple concepts into a single code (e.g., "Abrasion of the left knee").
    - Post-coordination: Breaking concepts down into atomic pieces (e.g., mapping "Abrasion" and "Left Knee" separately).

2026 Objectives and Key Results (OKRs)

- Nicole identified three primary high-level priorities for the year:
  - Foundational Standards: Establishing best practices for survey data integration.
  - Standardized Vocabulary: Developing a reliable pipeline for vocabulary additions.
  - Community Dissemination: Sharing findings and methodologies with the broader OHDSI community.

Action Items

- Piper Ranallo: Invites members interested in co-authoring the overview paper on SAIs to email her at [sven0018@umn.edu](mailto:sven0018@umn.edu).
- Alexander Davydov: To update his presentation slides with concrete examples of question-answer pairs and mappings.
- Diane Corey & Other Members: To provide use case examples of complex or confusing mapping scenarios (especially those involving pre/post-coordination) for review at the next meeting.
- Nicole Gerlanc: To add Ela Najafi to the official group invite list and share Alexander’s slides with the group.