**Date:** ﻿Tue, Aug 5﻿ 

**Attendees:** Michelle Hudson, Diane Corey, Akexander Davydov, Yangmei Li, Tamara Litwin, Nicole Gerlanc, Masha Khitrun, James Lacey Jr, John Gresh, Vlad Korsik, phone number, Stephanie Hong, Julie Lanoue, Katie O'Brien, 

[Meeting Recording](https://youtu.be/yTIuUxqpllg)


- - -

## Agenda

- 1. Introduction of new attendees 
- 2. Landscape assessment relaunch - [https://forms.gle/f18ufspAFT3jSYrk6](https://forms.gle/f18ufspAFT3jSYrk6)
- 3. Introduction to the 2025 Vocabularyathon (Alexander Davydov) - **[https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936](https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936)**
- 4. Introduction to AI-READI Survey Data Element Custom Concept (Stephanie Hong)
- 5. Other topics for the CDM Survey Sub-group workshop
- 6. Proposal to move meeting to 10:00 am

## Discussion

**1. Introduction of new attendees **

- Stephanie Hong - Joined faculty at Johns Hopkins, working on data transformation pipelines (NC3, claims data like CMS, and now surveys through AI-READI, as well as the FIRE resource data). Stephanie will be sharing custom projects they're using to map the data. 

**2. Landscape assessment relaunch - [https://forms.gle/f18ufspAFT3jSYrk6](https://forms.gle/f18ufspAFT3jSYrk6)**

- We want to get follow up information about what people have done or are doing so we can create a resource of githubs, etc., that are available for surveys to date and go from there. We want a true assessment of the work that's out there and want to share what you've accomplished with ETLs. Please fill out the survey and send it to colleagues who may be working on surveys and OMOP as well, or are interested in doing so. 
- **Introduction to the 2025 Vocabularyathon (Alexander Davydov) **
  - **[https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936](https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936)**
    - Over time, the vocabulary system has acquired problems, represented in the iceberg. What if we sit together and run a Vocabularyathon to chip away at the problems at the Global Symposium this year?
    - Alexander outlines the format for the Vocabularyathon -- we don't expect the problems to be solved on site -- "Many will require substantial follow-up effort, but we aim to produce shared understanding and direction to start up long-term collaboration within these groups."
    - Site overview: 
      - Speak up in the site thread. **[https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936](https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936)**
      - If any of the above topics resonate, or you have a different general (not local!) vocabulary issue, add your name and ideas below. We’re shaping the issue/team lists from now on.
      - Join the Vocabulary WG session this Sunday at the European OHDSI Symposium in Hasselt.
      - We’ll discuss this initiative live and start organizing further actions.
  - A limited number of us are going to the symposium, but we'd like to spend time on our September meetings fleshing out our concerns, etc. to get represented when we meet in person at the Symposium. We expect to have the problem statement formulated so we can hit the ground running at the in-person meeting. 
- **Introduction to AI-READI Survey Data Element Custom Concept (Stephanie Hong, if available)**
  - Slides: 
  - Supported by the NIH Bridge2AI Common Fund, AI-READI is generating an ethnically sourced and comprehensive dataset from 4,000 participants on T2DM. 
  - Data collection used 47 custom designed survey instruments to capture a broad spectrum of information. Each survey question and answr option were standardizd to fit externally managed standard terminology allowing for consistent, interoperable data representations in 5.3.1 OMOP. Surveys were collected in REDCap. 
  - Elements not captured in OMOP: (Gaps - not mappable with existing concepts)
    - Worrying about the future and the possibility of serious complications
    - Treated unfairly based on race/ethnicity
    - Some questions were complex in a way that both the question part and the answer part have to be merged as a concept. (Has a doctor or other healthcare professional ever told you that you have/had ... a heart attack, stroke, etc) (if yes, they also map the condition in the condition domain) 
    - What are the use cases for wanting to keep a question/answer pair vs. just keeping fact? What is the use case for maintaining the question/answer pair vs. just "heart attack"? 
      - planned analysis for this information vs. maintaining the completeness of a survey
      -  analysts need to know whether a question was answered (even if negative) and not missing data/don't know. In order for the statistician to do that, does it need to be in OMOP? Should those analyses happen outside of OMOP? Is there a use case for doing it inside OMOP? 
      - Use case: question-answer pairs for pooling across surveys, not just facts
      - Knowing what standard surveys people are already mapping to would be helpful 
- **Other topics for the CDM Survey Sub-group workshop**
  - Established topics: 
    - Mapping question-answer pairs vs. facts and use cases for these
      - "Preserving the information with question-answer pairs is more flexible and future-proof" - Tamara
      - Keeping all of the data (question-answer and facts) in OMOP keeps it in one place vs. having to find other documentation
    - Gathering a list of specific vocabulary mappings that have been done for surveys
  - Proposed topics: 
    - Problems with moving local mapping to standardized mapping -- what if multiple local mappings have slightly different versions of the same question/answer pairs? 
      - Is this a similar problem to mapping EHRs across countries? 
- **Proposal to move meeting to 10:00 am**
  - Most people are in agreement with this -- Nicole will ask those not on today's call. 

Action Items

- [ ] Nicole: share Stephanie's materials from her presentation today
- [ ] Everyone: review Stephanie's materials and prepare to give feedback on the August 19 meeting
- [ ] Review the Vocabularyathon site and add your interest/ideas: **[https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936](https://forums.ohdsi.org/t/vocabularyathon-2025-chipping-away-at-the-bummock/23936)**
- [ ] Fill out and share the landscape assessment survey: **[https://forms.gle/f18ufspAFT3jSYrk6](https://forms.gle/f18ufspAFT3jSYrk6)**
- [ ] Think about additional challenges/ideas to discuss at the Symposium 
