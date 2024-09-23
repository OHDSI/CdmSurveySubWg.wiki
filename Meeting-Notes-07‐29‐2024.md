**Date:** 07-29-2024 

**Attendees:** Thomas Ahearn, Nicole Gerlanc, Kai Yin Ho, Tamara Litwin, Brandy Mapes, Soyoun Moon, Katie O'Brien

**Speaker:** Oleg Zhuk

[Meeting Recording](https://youtu.be/Axi-ddr1U6o)

---

## Agenda
1. Entity Attribute Value Model Data in Handling OMOP CDM, Oleg Zhuk
2. Landscape Survey, continued ([Past Discussion](Meeting-Notes-06%E2%80%9024%E2%80%902024))

## Discussion
- **Entity Attribute Value Model Data in Handling OMOP CDM, Oleg Zhuk:** 
  - Issues
       - Survey vocabularies are heterogenous in structure and standard OMOP codes are often misused
       - There is only one concept representing each clinical event, but sometimes people want to ask closely related but sufficiently different questions for this to be effective.
       - There should be no negative information. No concept should represent the absence of evidence 
       - No timing should be present in vocabularies. To get/analyze time information, queries should be run
       - Sometimes questions are same, but answer choices are different. This also creates significant issues with mapping.
  - Recommendations
       - Make question specific changes
       - Add one field (value_source_concept_id) into two tables (observation & measurement)
       - Align definition of the CDM fields with the mapping practice & expectations
  - Questions & Discussion
       - Benefits & logic of mapping to non-standard vs. working within standard concepts
           - Standard concepts violate the vocabulary principe of "unique standard concepts"
       - Examples of standard vs. non-standard concepts
           - Most drugs are standard
           - Zhuk stated he only creates meaningful standard concepts, meaning he does not create standard concepts for every non-standard concept. Not every concept is meant to be standardized because some vary meaningfully from survey to survey; wants to allow those running those individual surveys to create their own (non-standard) concepts.
       - Vocabulary should deal with matching survey data to EHR data. Zhuk states some custom logic could be created to deal with this issue.
- **Landscape Survey, continued:** ([Past Discussion](Meeting-Notes-06%E2%80%9024%E2%80%902024))