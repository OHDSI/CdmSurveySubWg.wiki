## MM/DD/YYYY 
Agenda: 
- bullet 1
- item 2

Action Items:
- X
- Y
- Z


## [02/05/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group%20Kick-off-20240205_100329-Meeting%20Recording.mp4?csf=1&web=1&e=tPpdlz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
Agenda: 
- Introductions
  - Brandy Mapes - Vanderbilt University Medical Center – Research Director, All of Us
  - James Lacey - Beckman Research Institute of City of Hope – PI California Teachers Study, Member Cohort Consortium Steering Committee, Past Chair Cohort Consortium Steering Committee 
  - Katie O'Brien - National Institute of Environmental Health Sciences - Sister Study, Connect questionnaires, Premenopausal Breast Cancer Collaborative, OC3
  - Magda Meir - United Kingdom National Health Services – Head of Data Engineering for Our Future Health
  - Michael Cook – United Kingdom National Health Services – Executive Director of Science for Our Future Health
  - Montse Garcia-Closas – Institute of Cancer Research – PI Generations Cohort, former PI Connect, Confluence, Breast Cancer Risk Prediction Project
  - Nicole Gerlanc – National Cancer Institute – Data Analyst Lead Connect for Cancer Prevention
  - Tamara Litwin – National Institute of Health – Epidemiologist for All of Us
  - Tom Ahearn – National Cancer Institute – Confluence, Breast Cancer Risk Prediction Project
- Status
  - Variable presentation on CDM call 10:00 am ET Feb. 6, invite was forwarded
    - Link to meeting recording - https://ohdsiorg.sharepoint.com/sites/Workgroup-CommonDataModel/Shared%20Documents/General/Recordings/CDM%20WG%20Meetings%202022%20-%20First%20Tuesday-20240206_100315-Meeting%20Recording.mp4?web=1&referrer=Teams.TEAMS-ELECTRON&referrerScenario=MeetingChicletGetLink.view.view
   - Other Survey work
     - Nicole – Other groups have been working with survey data with OMOP but not in a holistic way.  We will be the first group creating an extension table and trying to make mapping widely available.
     - Brandy – All of Us specific survey vocabulary is within the observation table Physical measurements captured during clinic visits are stored with the same vocabulary but in the measurement table.  The vocabulary is named PPI and is available in Athena.
       - All of Us vocabulary in Athena https://athena.ohdsi.org/search-terms/terms?domain=Observation&vocabulary=PPI&page=1&pageSize=15&query= 
       - Info on All of Us survey data collection and standardization methods: https://support.researchallofus.org/hc/en-us/articles/6085114880148-Introduction-to-All-of-Us-Survey-Collection-and-Data-Transformation-Methods
       - UK Biobank also has a vocabulary with OMOP 
- OKRs (Objectives and Key Results) – Suggestions/Discussion 
  - Nicole 
    - Define use cases for mapping survey data to OMOP and using survey data with EHR.
  - Tamara  
    - Landscape analysis of what’s available already, who’s done it, and how was it done
    - Not necessarily for the first year, define a best practices guide for cohorts that want to map survey data. 
  - Jim 
    - Articulate what the end result looks like or the value proposition for a cohort.
    - Identify the platform and the environment where this working group does its work and keeps its information related to the work.
    - Best practices guide or tutorial should be geared toward those new to OMOP and mapping and include how to get started and define the process in a way that helps those using not feel overwhelmed. 
  - Discussion Notes:
    - Montse: Request clarification on where we start.
    - Nicole: What we may need to do is think about what our endpoint is and work backwards from there, define the steps we need to get there.
    - Brandy: Is the main objective to provide best practices on how to transform local data to the OMOP model but not necessarily get the vocabulary add to OMOP itself?
    - Nicole: We want to build the vocabulary because that’s a stopping block and one that allows for the highest resolution possible as well as provide the best practices.
    - Jim: Harmonization between cohorts seems one of the key goals and is what’s going to make cohort’s lives easier.  Need to think about approach for both brand new and experienced cohorts.
    - Montse: Observation of what’s happened so far will be very informative.  Seems to be tendency towards a post approach to standardizing/harmonizing.

Action Items:
- Standing meeting time
  - Invite sent for standing meeting every two weeks.  Canceled for Feb. 19 due to Federal holiday.
- GitHub
  - Location pending a reply from Clair.


## [03/04/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group%20Kick-off-20240304_100612-Meeting%20Recording.mp4?csf=1&web=1&e=k0JMQv&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
Agenda: 
- Defining a Quorum
  - Gerlanc proposes a simple majority for quorum (>50% of members) due to the group meeting twice a month
    - No objections raised
- OKRs (Objectives and Key Results) - Suggestions/Discussion
  - Gerlanc outlines the importance of defining goals for the year
  - She suggests working backwards from the desired outcome to identify steps needed to achieve it
  - A mission statement to define the group's long-term goals is also proposed
  - The remaining agenda items (defining cases, building vocabulary, landscape analysis) are seen as means to achieve the desired outcome
  - Gerlanc opens the floor for discussion on the desired end result
  - The following potential objectives are discussed: 
    - Define the end result for mapping survey data to OMOP
    - Build a vocabulary to encompass survey question types
    - Create a landscape analysis of existing resources
    - Develop tools to facilitate mapping

Action Items:
- Nicole
  - Investigate OMOP working group procedures
  - Determine if there are formal bylaws or specific requirements for working groups
- Nicole
  - Establish a GitHub repository under the OMOP organization for the working group 
- All 
  - Review the Phoenix Toolkit as a potential resource for common survey data elements
  - Link to Phoenix Toolkit (from Tamara Litwin) - https://www.phenxtoolkit.org/

Next Steps
- The group agrees that conducting a landscape analysis to identify existing resources (e.g., Athena vocabulary, LOINC, SNOMED) is a crucial first step

Additional Notes
- Brandy Mapes expresses concern about the potentially overwhelming task of building a comprehensive vocabulary
- Tamara Litwin suggests focusing on a core set of commonly collected survey data elements as a starting point.
- Google Gemini was used to assist with minutes.


## [03/18/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group%20Kick-off-20240318_100417-Meeting%20Recording.mp4?csf=1&web=1&e=pfLXsW&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
Agenda: 
- Updates
  - Have not received link from OHDSI yet for GitHub Repo
  - Nicole will update invite to remove "Kick-off"
- OKRs
  - Landscape analysis
    - Review of documentation
      - Resources mentioned during the call:
        - https://www.phenxtoolkit.org/
        - ScHARe CDM - https://cde.nlm.nih.gov/cde/search?q=ScHARe&nihEndorsed=true
        - Request for information from the NIH CDE Repository - [https://bit.ly/3T3Q3U3](https://gcc02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fbit.ly%2F3T3Q3U3&data=05%7C02%7Cnicole.gerlanc%40nih.gov%7C9b0e68a43ed143ef22d208dc4376a37d%7C14b77578977342d58507251ca2dc2b06%7C0%7C0%7C638459424023214207%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=otW2LDOIKQex83m8e1w4hx9YROZLRW9KEj4ZkpTQ6pY%3D&reserved=0) 
     - Create survey to solicit information about other OMOP survey work
       - Develop a survey to gather information on existing surveys mapping to OMOP
       - Ask for biggest needs for mapping and most important survey elements
       - Promote the survey through the OHDSI community call and OHDSI forums
     - Crowd source collection and collation of information
       - Model used by CDM working group for April Olympians to gather, collate and post resource for the CDM described
     - Invite speakers from cohort studies that have mapped to OMOP
       -  Links to our workgroup GitHub and OHDSI Workgroup page should be available to invited speakers as well as a mission statement. 
       -  Suggested cohorts to invite:
          - All of Us
          - UK Biobank 
          - CPS
          - Nutrition for Precision Health
          - CPRD
          - Other UK funded groups
       -  It would be helpful to provide the invited speakers with a list of questions or discussion points
  - Use cases
     - Will be developed as part of the OKRs.
     - Tom Ahearn and Jim Lacey to present on the needs of their cohorts and their value propositions for mapping to OMOP at the next meeting, April 1

Action Items:
- Brandy
  - Will present on the All of Us process at the April 15 meeting
  - Will invite someone from Nutrition for Precision Health to speak as well
- Michael
  - Will investigate other possible groups to invite in the UK
- Montse
  - Will investigate other UK funded groups for possible presenters
  - Will invite Alpa Patel to present on CPS
  - Will invite UK Biobank author to present
- Nicole
  - Write a draft of our Mission Statement and OKRs
  - Will Invite Craig S. Mayer from CRPD to present
  - Will work on a draft of survey questions/questions for speakers

References posted in chat
- UK Biobank - https://pubmed.ncbi.nlm.nih.gov/36227072/ 
- CRPD AURUM - https://pubmed.ncbi.nlm.nih.gov/38046363/ 


## [04/15/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240415_100700-Meeting%20Recording.mp4?csf=1&web=1&e=ea8w1A&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
Agenda: 
- Updates
  - We have a GitHub site, https://github.com/OHDSI/CdmSurveySubWg
  - Nicole will reach out to Craig Sachson when he returns from vacation about getting added to the OHDSI workgroup page.
  - We are scheduled to present our Mission Statement and OKRs to the CDM Workgroup on May 7 at 10 am ET.
  - Other
- Presentations
  - Jim Lacey – California Teachers Study
  - Tom Ahearn – Breast Cancer Risk Prediction Project
  - Review of Mission Statement and OKRs


## [04/29/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240429_100851-Meeting%20Recording.mp4?csf=1&web=1&e=Baco06&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
No recorded agenda.


## [06/24/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240624_100327-Meeting%20Recording.mp4?csf=1&web=1&e=15fcP7)
Agenda: 
- Introduction
  - Soyoun Moon – Summer fellow, helping with minutes, agenda, and setting up wiki
  - Hayden Spence – Research consultant, work in the prevention area, OHDSI, Chiron Cohort
- Updates
  - OKRS presented to the CDM Workgroup on May 7 and the OHSDI community June 7
    - No suggestions made
    - Got word out, officially have workgroup page on OHSDI
  - Updates to wiki coming soon
    - Another resource for people interested
    - Keep work documented
- Upcoming Speakers
  - Quorom for speakers
    - Want to keep consistent with meetings over the summer
    - Keep contact over email
    - Agenda and minutes will be shared
  - Hayden Spence – July 8th (next meeting)
  - Oleg Zhuk – TBD
    - Still organizing, will give us a date soon
  - Other invitations
    - Jim and Katie haven’t heard back from anyone
- Landscape Survey Content
  - Other people have been doing survey work – trying to find out within the community     - Brainstorm ideas and discuss (will send out to rest of group for further feedback and development)
    - Organized questions in order of research life cycle
    - Name 
    - Institution
    - Country
    - Role
    - Links to documentation (Code, GitHub) data dictionary
      - To minimize burden on participants, reusability
    - Details about survey
      - Created survey
      - Using a preexisting tool/survey, any modifications made
      - Versions of a survey if they submitted multiple
      - Reassessments, Cadence (PHQ 9, etc.)
      - Estimate of number of responses
      - Link to survey info 
      - Method of capture
        - Paper, electronic, RedCap (free, Phoenix tool kit can be used), Qualtrics, SurveyMonkey
        - See what is predominant
      - Challenges with proprietary software
      - Is the data public?
      - Survey language(s)
        - Even differences between English speaking countries (https://forums.ohdsi.org/t/dealing-with-multiple-races-and-other-exceptions/20091) 
      - Experience or satisfaction type surveys that aren’t linked to individual data, population level, no linkage to patient ID
  - Details about data and processing
    - How is metadata stored/represented
    - Structure of data, tabular, JSON
    - Database
    - Creation of extension tables or vocabulary, use of additional standardized vocabularies (outside of OMOP’s)
    - What use cases for mapping to OMOP
    - Neutrality 
    - What tools, software packages, best practices/methods were developed to map to OMOP
      - Answers may differ by role, nice to see variance
    - Summary scores
  - Triumphs and Challenges

Action Items:
- Soyoun and Nicole
  - Clean up notes
- All
  - Prioritize questions by next meeting

General Notes
- Define what is considered a survey
  - Instrument, questionnaire, inventory, assessment, screening tools, self-reported (could be through interviews)


## [07/08/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240624_100327-Meeting%20Recording.mp4?csf=1&web=1&e=15fcP7)
Agenda: 
- Introductions
- Upcoming Speakers
  - Oleg Zhuk – July 29th: Entity-Attribute-Value model data handling in OMOP CDM
  - Other invitations
    - Montse – will reach out to UK Biobank 
    - Brandy – reached out to Nutrition Precision Initiative, will follow up
- Today’s Speaker – Landscape Assessment
  - Hayden Spence – An Overview of Patient-Generated Health Data in U.S. Federal Healthcare Systems
    - Objective: examine key healthcare surveys conducted by federal agencies
    - Scope: primary focus on VA, HHS, and DoD
    - Importance of healthcare surveys: has seen lots of public health policy informed by survey data (monitoring health trends, program evaluations, research support)
    - Survey of Healthcare Experiences of Patients (SHEP) – every effort in allocating healthcare resources within VA almost always uses SHEP
    - Challenges: improving response rates, ensuring data integrity, safeguarding privacy and linking data
  - Questions and Discussion
    - Panel data - Hard to link same person across repeated measures. In some cases, because data is anonymized and unlinked for privacy. Linking patient healthcare data with healthcare survey is limited/not allowed
    - Different types of surveys, panels, assessments, etc. run into the same types of challenges with OMOP
    - Can think of useful instances of having SHEP in OMOP form: can be used with EHR data to see how well sample is being represented, can investigate whether the study population is being represented in cohort
    - Would like survey group to provide some sort of algorithm or indicator of when individuals would have been included in surveys (how well does the survey represent a personID based on their profile?)
- Landscape Survey Content - Continued
  - Organized questions in order of research life cycle
  - Name 
  - Institution
  - Country
  - Role
  - Links to documentation (Code, GitHub) data dictionary
    - To minimize burden on participants, reusability
  - Details about survey
    - Whether existing or created survey
    - Population or individual level
    - For interview assessments, who administers the instrument
    - If using a preexisting tool/survey, any modifications made
    - Versions of a survey if they submitted multiple
    - Reassessments, Cadence (PHQ 9, etc.)
    - Estimate of number of responses
    - Link to survey info 
    - Method of capture
    - Challenges with proprietary software
    - Is the data public?
    - Survey language(s)
    - Experience or satisfaction type surveys that aren’t linked to individual data, population level, no linkage to patient ID
  - Details about data and processing
    - How is metadata stored/represented
    - Structure of data, tabular, JSON
    - Database
    - Creation of extension tables or vocabulary, use of additional standardized vocabularies (outside of OMOP’s)
    - What use cases for mapping to OMOP
    - Neutrality 
    - What tools, software packages, best practices/methods were developed to map to OMOP
      - Answers may differ by role, nice to see variance
    - Summary scores


## [07/29/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240624_100327-Meeting%20Recording.mp4?csf=1&web=1&e=15fcP7)
Agenda: 
- Upcoming Speakers
  - Vaclav Papez – Aug. 19 - UKbiobank
  - Other invitations
- Today's Speaker
  - Oleg Zhuk - Entity-Attribute-Value model data handling in OMOP CDM
    - Issue: survey vocabularies are heterogenous in structure, standard OMOP codes are often misused
    - UK Biobank – Question  answers  ‘precoordinated pair’ (non-standard)  events
    - Add one field (value_source_concept_id) into two tables (observation, measurement)
    - Align definition of the CDM fields with the mapping practice and expectations
    - In the future, survey data can be modeled through the non-standard concepts
    - Questions and discussion:
      - Benefits and logic of mapping to non-standard versus working within standard concepts: standard concepts violate vocabulary principle of “unique standard concepts” – for each clinical entity there is only one concept representing it
      - What defines standard vs. non-standard concepts: drugs are mostly standard, measurements follow LOINC/SNOMED codes, surveys can’t be mapped to another survey (can’t standardize survey to survey, need to map to conditions, measurements, observations from existing codes)
        - Some codes in survey are non-standard and unmappable (no suitable target)
        - Zhuk - Will not create standards for every non-standard (will only create ‘meaningful’ standards)
- Landscape Survey Content - Continued
  - Need to define what is considered a survey
  - Instrument, questionnaire, inventory, assessment, screening tools, self-reported (could be through interviews)
  - Name 
  - Institution
  - Country
  - Role
  - Links to documentation (Code, GitHub) data dictionary
  - Details about survey
    - Whether existing or created survey
    - Population or individual level
    - For interview-based assessments, who administers the instrument
    - If using a preexisting tool/survey, any modifications made
    - Which version used with OMOP
    - Reassessments, Cadence 
    - Estimate of number of responses
    - Link to survey info 
    - Method of capture
    - Challenges with proprietary software if used
    - Is the data public?
    - Survey language(s)
    - Experience or satisfaction type surveys that aren’t linked to individual data, population level, no linkage to patient ID
  - Details about data and processing
    - How is metadata stored/represented
    - Structure of data, tabular, JSON
    - Database
    - Creation of extension tables or vocabulary, use of additional standardized vocabularies (outside of OMOP’s)
    - Use cases for mapping to OMOP
    - What tools, software packages, best practices/methods were developed to map to OMOP
    - Summary scores


## [08/05/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240624_100327-Meeting%20Recording.mp4?csf=1&web=1&e=15fcP7)
Agenda: 
- Upcoming Speakers
  - Vaclav Papez – Aug. 19 - UKbiobank
  - Other invitations
- Continued Discussion of Landscape Survey Content
  - New points of discussion
    - Where in the survey life cycle has been completed: If a survey is being assessed multiple times, this may influence whether the data is public
    - Are they still actively analyzing data?
    - Challenges with proprietary software
      - Challenges with open source software integration configuration
      - Administrative vs execution challenges
    - Data software question
      - Data processing section


## [08/19/2024](https://nih-my.sharepoint.com/:v:/r/personal/gerlancnm_nih_gov/Documents/Recordings/CDM%20Survey%20Working%20Group-20240624_100327-Meeting%20Recording.mp4?csf=1&web=1&e=15fcP7)
Agenda: 
- Today's Speaker - Vaclav Papez: “Transformation of the UK Biobank to the OMOP Common Data Model”
  - Objective: federated research related to COVID-19
  - UK Biobank: population level, longitudinal research study (500k patients ranging 40-69 years) across England, Scotland, Wales
o	Collects baseline phenotypic data, EHR (primary and hospital care), Cancer registry, National death registry, COVID-19 measurements, Imaging data, Genotypic data
  - Current challenges:
    - Wide format of baseline data
    - Proprietary baseline data codings
    - Diverse coding systems for HER
    - Diverse recording practice from different regional data providers
    - No existing mappings for some vocabularies
  - Survey data experience with baseline data (recorded using a bespoke coding system developed by UKB):
    - Participant current and past self-reported illnesses, medications, and procedures
    - Detailed socio-demographics and lifestyle data
    - Biospecimen, biomarkers
    - Anthropometric measurements
  - Mapping methods for baseline data:
    - Numeric fields
      - Concept/event mapping
      - Unit mapping
    - Boolean fields
      - Concept mapping when True
    - Discrete fields
      - Concept mapping
      - Value mapping
    - Had to create bespoke mapping for continuous, discrete, unit data types 
  - Baseline data processing – syntactic mapping
      - Source to stem_table to CDM
    - Wide to long format
  - Data fields annotated by OMOP Concept ID using the UK biobank Athena vocabulary
    - No mapping from nonstandard UK Biobank fields to standard SNOMED concepts  custom mapping tables (USAGI)
    - All semantically unmapped fields were transformed into the OMOP Observation domain with a Concept ID ‘0’ and the original field ID as the source value 
  - Results of baseline mapping
    - Not a lot of coverage for mapped used terms but a lot of coverage for mapped events
  - Challenges of questionnaire data in the CDM
    - Significant amount of preprocessing and consolidation across multiple fields
      - Many vocabularies and mapping tables
      - Each type of data required different mapping approaches
      - Insufficient number of OMOP measurement attributes
      - Explicitly captured negation and data missingness
      - Historical medical events are considered outside the observation period
- Questions:
  - Is any of the work/code reusable for other projects or cohorts, or was everything bespoke?
    - Yes, code for transformation is publicly available on GitHub
    - However, lot of the work is specific to UKB so not generalized code, but bits can be adopted
  - Do you think UBK benefitted from brining in an organization like The Hyve to help with the mapping? Do you think it would have been possible to do entirely in-house?
    - Depends on the expertise of the team members
  - What would you do differently if you had the chance?
    - Would do validation slightly different
    - Approach wasn’t always the most effective one
    - Would want to create an automatic or semi-automatic pipeline
