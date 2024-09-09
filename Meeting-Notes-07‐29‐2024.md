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
  - Issues: Survey vocabularies are heterogenous in structure and standard OMOP codes are often misused.
  - Recommendations
       - Add one field (value_source_concept_id) into two tables (observation & measurement)
       - Align definition of the CDM fields with the mapping practice & expectations
  - Questions & Discussion
       - Benefits & logic of mapping to non-standard vs. working within standard concepts
           - Standard concepts violate the vocabulary principe of "unique standard concepts"
       - Examples of standard vs. non-standard concepts
           - Most drugs are standard
           - Zhuk stated he only creates meaningful standard concepts, meaning he does not create standard concepts for every non-standard concept
- **Landscape Survey, continued:** ([Past Discussion](Meeting-Notes-06%E2%80%9024%E2%80%902024))