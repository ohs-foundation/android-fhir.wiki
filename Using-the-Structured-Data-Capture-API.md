## Introduction
This library is a partial implementation of the Structured Data Capture FHIR IG on Android. It includes the UI components and APIs to capture healthcare data using FHIR questionnaires. The library offers a number of benefits to implementers looking to build FHIR compliant solutions:

1. Advanced questionnaires including enabling of questions and groups based on complex logic, drop-downs driven by answers to other questions
2. Support for populating questionnaires from existing clinical data based on the current patient, encounter via [Expression Based Population](http://build.fhir.org/ig/HL7/sdc/populate.html#exp-pop)
3. Support for extracting data elements from a completed QuestionnaireResponse to generate other FHIR resources such as Observations, Conditions, Allergies etc via [Definition Based Extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-extract)

## Authoring FHIR Questionnaires
There are a number of existing tools that can be used to author FHIR Questionnaires. The FHIR website has a list of tools including https://lhcforms.nlm.nih.gov/

## Common SDC Examples
* Pagination
* Auto-complete (filter forward)
* Definition Based Extraction

