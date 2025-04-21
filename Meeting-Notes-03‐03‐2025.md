**Date:** 03-03-2025

**Attendees:** Thomas Ahearn, Jeya Balasubramanian, Tal Cohen, Jonas De Almeida, Eddy Frankenberger, Montse Garcia-Closas, Sanjay Hegde, Nicole Gerlanc, Julia Lanoue, Yangmei Li, Tamara Litwin, Katie O'Brien, Leila Orszag

[Meeting Recording](https://youtu.be/zYIzmTejMeM)

---

## Agenda
1. Introductions
2. Epiharmony Presentation (Jeya)

## Discussion
- **Introductions**
  - Jonas De Almeida: Senior Investigator in DCEG
  - Tal Cohen: Data Engineer with Montse's group
  - Sanjay Hegde: Data Engineer with Montse's group
- **epiHarmony**
  - Leveraging LLMs and linked data technologies for decentralized data harmonization
  - Definitions
      - Data Harmonization: process of standardizing disparate data from different sources into a consistent structure & format
          - Vocabulary mapping: resolving semantic differences in data terminologies
          - Data transformation: transforming datasets into a consistent structure & format
          - Quality control: validating data consistency against the specified structure & format
      - Data Schema: standard on how to organize and format data (includes technical & descriptive metadata)
      - Harmonization: includes a source schema (metadata of the dataset that needs to be standardized) and a target schema (metadata of the standard)
  - Embedding model
      - Maps string to a numeric vector such that strings that are semantically similar are closer together than those that are dissimilar 
      - Project source & target datasets into the project space
      - Vector similarity search: pairwise comparison after query is embedded into same space as dictionaries
           - K nearest neighbors search then use LLM to compare the neighbors to find closest match
           - Do backwards search based on given neighbor choice to deal with many to one/one to many situations
           - Use LLM to combine variables in a way that makes sense, if needed
  - FAIR
      - Linked data framework is the most FAIR
      - Data model: abstract specification on how data should be structured (e.g. tabular data, data dictionary, Resource Description Framework)
      - Serialization format: implementation of a data model (e.g. JSON, JSON schema, JSON-LD)
           - JSON is a web native format, simplifying integration with web technologies
           - Flexible schema & data structures
      - More on [JSON Schema](https://json-schema.org/)