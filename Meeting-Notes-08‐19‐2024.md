**Date:** 08-19-2024

**Attendees:** Thomas Ahearn, Kai Yin Ho, Julia Lanoue, Tamara Litwin, Nicole Gerlanc, Katie O'Brien

**Speaker:** Vaclav Papez

[Link to Recorded Meeting](https://youtu.be/G83OUnYqt0o)

---

## Agenda
1. Transformation of the UK Biobank to the OMOP Common Data Model, Vaclav Papez

## Discussion
- **Transformation of the UK Biobank to the OMOP Common Data Model, Vaclav Papez:**
  - [Paper Link]([10.1093/jamia/ocac203](https://doi.org/10.1093/jamia/ocac203))
  - Objective: Federated research related to COVID-19.
  - UK Biobank Description
      - Population level
      - Longitudinal research study of 500k patients ranging 40-69 years
      - Participants located across England, Scotland, Wales
  - Data Collection Types & Sources
      - Baseline phenotypic data
      - Electronic health records (EHR) from primary care centers & hospitals
          - Imaging data
      - Cancer registry
      - National death registry
      - Genotypic data, including biomarkers
      - Sociodemographic & lifestyle data
  - Current Challenges
      - Wide format of baseline data
      - Proprietary baseline data codings
      - Diverse coding systems for EHR
      - Diverse recording practice from different regional data providers
      - No existing mappings for some vocabularies
  - Survey Data Experience & Mapping Methods
      - Numeric fields: concept & event mapping, unit mapping
      - Boolean fields: concept mapping
      - Discrete fields: concept mapping, value mapping
      - Had to create bespoke mapping for continuous, discrete, unit data types 
      - Baseline data processing – syntactic mapping
         - Source to stem_table to CDM
         - Wide to long format
      - Data fields annotated by OMOP Concept ID using the UK biobank Athena vocabulary
         - No mapping from nonstandard UK Biobank fields to standard SNOMED concepts to custom mapping tables (USAGI)
         - All semantically unmapped fields were transformed into the OMOP Observation domain with a Concept ID ‘0’ and the original field ID as the source value 
  - Results of Baseline Mapping
      - Not a lot of coverage for mapped used terms but a lot of coverage for mapped events
  - Challenges of Questionnaire Data in the CDM
     - Significant amount of preprocessing and consolidation across multiple fields
       - Many vocabularies and mapping tables
       - Each type of data required different mapping approaches
       - Insufficient number of OMOP measurement attributes
       - Explicitly captured negation and data missingness
       - Historical medical events are considered outside the observation period
   - Questions
       - Code for transformation is available on GitHub; however, much of the work is not generalizable because it was developed specifically for UK Biobank
       - If given the chance to do this again, Papez would use an automatic or semi-automatic pipeline for validation
 