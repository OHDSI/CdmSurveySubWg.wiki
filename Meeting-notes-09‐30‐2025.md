**Date:** 2025-09-30

**Attendees:** Michelle Hudson, Diane Corey, Nicole Gerlanc, Piper Renallo, Alexander Davydov

Recording: https://youtu.be/SVlvoM-gEGk 

---

## Agenda
1. Problem space discussion led by Nicole Gerlanc


## Discussion
- **Problem space discussion:** 
- Work as a community to align solutions
  - Solutions adopted should not conflict with current solutions for other clinical data types
  - Should apply at a use case level and not be project specific
  - Solutions should take into consideration the types of analyses to be done within the OHDSI framework
- Survey definition
  - Surveys are systematic data collection tools used to gather self-reported information from a sample of respondents through a series of questions administered through various research modes such as paper questionnaires, interviews, or online forms. They gather both quantitative data (numerical, ordinal, interval, ratio) and qualitative data (categorical, textual).
    - Does "interview" in the above statement capture the fact that the self-reported information may be ultimately reported by a clinician, etc on behalf of a patient? What about clinicians observations vs. patient reporting? 
    - Does changing self-reported to "patient-reported" help clarify?
    - Does this not include surveys where informant- (parent- or teacher- etc) reported assessments are the norm? 
  - What are sub-types, e.g. psychometric?
  - Do we have a use case for each sub-type?
  - Survey, questionnaire, assessment, test, battery -- this is a broad class of things that share in common a structured, formal instrument created to collect information. 
  - A survey - a collection of standard questions and standard answers - collecting a set of observations that are comparable across time and across different samples. This differs from psychometric instruments. Does it make sense to try to address all subtypes?
  - Some discussion of EAV structure and how it relates to surveys. 
- Use case considerations - a use case would answer all these questions, and then we'd see what is needed from vocabulary to support that use case. 
  - Sub type - describe your instruments
    - Custom
    - Standardized/validated
    - Psychometric
  - Mapping type and why you are using/want to use it
    - Facts
    - Question/Answer pairs
    - Triplets - check September 2 recording for some discussion on triplets relating to instruments
      - For AI-READI, triplets also include dual mapping into two domains
  - Analytic goals - Why do we want to get survey data into OMOP?
    - Harmonize/pool data from other studies
    - Use OMOP tools
      - Are survey specific tools needed?
    - Combine with other OMOP mapped types of clinical data
    - Other goals for using OMOP with survey data? Are some things not appropriate to map because there aren't tools for it in OMOP?
- Vocabulary needs
  - 1. Insufficient standard concepts for survey content:
    - The core challenge is that standard OMOP vocabulary is insufficient for mapping survey items, necessitating the creation of custom concept ids. 
    - Lack of standard OMOP concepts, especially for social and behavioral data. (which are different from what we see in claims and EHR data)
    - Validated instruments - 
    - What is our process for promoting custom concepts that have been successfully mapped by community groups?
    - Discussion of submission to SNOMED and LOINC as well as an OMOP extension. Some items are out of scope for SNOMED and LOINC, so they would have to stay within an OMOP extension. 
    - Issues: Adding things might increase duplication
 