**CDM Meeting ﻿2026-01-20﻿** 

- **Date:** ﻿2026-01-20﻿ 
- **Attendees:** Michelle Hudson, Nicole Gerlanc, Piper Ranallo, Ela Najafi, Ben Hamlin, Katie O'Brien, Renske Los, Xuelu Liu, Yangmei Lei

[Recording: https://youtu.be/U14N_ul1J3g](https://youtu.be/U14N_ul1J3g)

- **Agenda**
  - Use cases for proposed mapping
  - Other participating workgroups
  - 2026 OKRs
- **Discussion**
  - **Use cases for proposed mapping**
    - Piper shared a document identifying existing **OMOP assessment-related concept classes**, including staging and scales, survey, module, topic, question, question source, and answer. 
    - **Recap:** The group discussed the necessity of establishing a **standardized model** for assessment instruments in OMOP because current source vocabularies (LOINC, SNOMED, C-DISC, PPI/All of Us, UK Biobank) represent relationships inconsistently. For example, LOINC often groups instruments and subscales under a single "survey" class, while SNOMED uses "staging and scales".
    - The discussion highlighted the difference between mapping a **question-answer pair** (e.g., "Have you been told you have asthma?" - "Yes") and mapping the **"fact" or clinical meaning** derived from it (e.g., a "History of asthma" finding). 
    - Nicole introduced **"Quest,"** an open-source software that facilitates questionnaire development by assigning concept IDs during the design phase to ensure internal harmonization and hierarchical data storage in JSON format.
    - Diane Corey suggested including **complex validated instruments** and **functional tests**—such as six-meter walk tests or muscle tapping tests—which involve physical actions and clinician-reported scores rather than simple participant responses.
  - **Other participating workgroups**
    - The group is coordinating with the **Vocabulary group** to define a pipeline for adding new vocabularies and deduplicating entries where customized study vocabularies overlap with standards.
    - There is ongoing coordination with the **Tooling group** (represented by Renske and Anique) to ensure the proposed mapping model supports future automated tools.
  - **2026 OKRs**
    - The high-level objectives focus on three areas: the **overall representation** of assessment instruments (surveys, sections, and scores), the **detailed representation** of components (questions, answers, and facts), and **filling vocabulary gaps** for instruments used in routine practice that currently lack standard codes.
    - The group aims to finalize a proposal for a standard model by May, with a drafting kick-off meeting scheduled for the following week to divide labor and recruit specialized help for modeling.
- **Action items**
  - **Nicole Gerlanc:** Send the group links to the "Quest" software, sample surveys, and the data dictionary via email.
  - **Michelle Hudson:** Incorporate the links provided by Nicole into the official meeting minutes.
  - **Diane Corey:** Provide examples of **convoluted or disease-specific validated instruments** and functional tests to use as test cases for the proposed model.
  - **Piper Ranallo:** Continue developing the **relationship matrix** to identify how different vocabularies currently model assessment components.
  - **Nicole Gerlanc & Anna Astropolitz:** Set the agenda for next week’s kick-off meeting to assign drafting tasks for the Steering Committee proposal.