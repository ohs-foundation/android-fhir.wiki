# Outline
1. [Introduction to the SDC API](#introduction-to-the-sdc-api)
2. [Adding the library to your project](#adding-the-library-to-your-project)
3. [Authoring FHIR Questionnaires](#authoring-FHIR-questionnaires)
4. [Common item-control examples](#common-item-control-examples)
5. [Pagination](#pagination)

## Introduction to the SDC API
This library is a partial implementation of the [Structured Data Capture FHIR IG](http://build.fhir.org/ig/HL7/sdc/) on Android. It includes the UI components and APIs to capture healthcare data using FHIR questionnaires. 

The library offers a number of benefits to implementers looking to build FHIR compliant solutions:

1. Advanced questionnaires including enabling of questions and groups based on complex logic, drop-downs driven by answers to other questions
2. Support for populating questionnaires from existing clinical data based on the current patient, encounter via [Expression Based Population](http://build.fhir.org/ig/HL7/sdc/populate.html#exp-pop)
3. Support for extracting data elements from a completed QuestionnaireResponse to generate other FHIR resources such as Observations, Conditions, Allergies etc via [Definition Based Extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-extract)

## Adding the library to your project

For instructions on how to add the data capture library to your project - [see here](Structured-Data-Capture-Library-User's-Guide)

## Authoring FHIR Questionnaires
There are a number of existing tools that can be used to author FHIR Questionnaires. The FHIR website has a list of tools including https://lhcforms.nlm.nih.gov/

## Common item-control examples
All of these examples and others are available within the SDC Gallery App. If you would like to contribute other examples please reach out.

### Questionnaire with different form item controls
Using the FHIR SDC specification it is possible to author advanced Questionnaires that can be rendered as forms for data input within an application. Some common examples include:

* Drop down lists
* Auto-complete (filter forward)
* enableWhen logic

NOTE: Currently all answerOptions[] should be inlined. In upcoming releases, contained and locally stored expanded valueSets will be supported

**Ex 1: Drop Down Lists and multiple select options**

The default behaviour of the drop-down extension is to create a single item selection from a set of defined options. This will be rendered as a drop down list.

```
{
      "type": "choice",
      "code": [],
      "extension": [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
          "valueCodeableConcept": {
            "coding": [
              {
                "system": "http://hl7.org/fhir/questionnaire-item-control",
                "code": "drop-down",
                "display": "Drop down"
              }
            ],
            "text": "Drop down"
          }
        }
      ],
      "required": true,
      "linkId": "3",
      "text": "Please select your nationality",
      "prefix": "Q3:",
      "answerOption": [
        {
          "valueCoding": {
            "code": "south-africa",
            "display": "South Africa"
          }
        },
        {
          "valueCoding": {
            "code": "zimbabwe",
            "display": "Zimbabwe"
          }
        },
        {
          "valueCoding": {
            "code": "mozambique",
            "display": "Mozambique"
          }
        },
        {
          "valueCoding": {
            "code": "malawi",
            "display": "Malawi"
          }
        }
   ]
```

This can be extended to create a multi-select set of check-boxes by adding the **repeats: true** option to the item definition in the Questionnaire Resource. 

```
"item": [
        {
          "text": "In the past two weeks have you experienced ANY of these symptoms?",
          "type": "choice",
          "linkId": "1.1.0",
          "required": true,
          "repeats": true,
          "extension": [
            {
              "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
              "valueCodeableConcept": {
                "coding": [
                  {
                    "system": "http://hl7.org/fhir/questionnaire-item-control",
                    "code": "drop-down",
                    "display": "Drop down"
                  }
                ],
                "text": "Drop down"
              }
            }
          ],
          "answerOption": [
            {
              "valueCoding": {
                "code": "386661006",
                "display": "Fever",
                "system": "http://snomed.info/sct"
              }
            },
            {
              "valueCoding": {
                "code": "13645005",
                "display": "Shortness of breath",
                "system": "http://snomed.info/sct"
              }
            },
            {
              "valueCoding": {
                "code": "49727002",
                "display": "Cough",
                "system": "http://snomed.info/sct"
              }
            },
            {
              "valueCoding": {
                "code": "44169009",
                "display": "Loss of smell",
                "system": "http://snomed.info/sct"
              }
            }
          ]
        }
      ]
    },
```

**Ex 2: Auto-complete (filter forward)**

To enable the auto-complete item control, add the following extension.
```
"extension": 
      [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
          "valueCodeableConcept": {
            "coding": [
              {
                "system": "http://hl7.org/fhir/questionnaire-item-control",
                "code": "autocomplete",
                "display": "Auto-complete"
              }
            ],
            "text": "Auto-complete"
          }
        }
      ],
```

Ex 3: enableWhen

[Todo: add snippet]

### Pagination
The pagination extension is useful for constructing multi-step forms from a single Questionnaire. To enable pagination add the extension to a group of items. Reference example [link to gallery app]

```
{
  "resourceType": "Questionnaire",
  "id": "client-registration-sample-paginated",
  "status": "active",
  "date": "2021-05-18T07:24:47.111Z",
  "item": [
    {
      "linkId": "1",
      "text": "Page 1",
      "type": "group",
      "extension": [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
          "valueCodeableConcept": {
            "coding": [
              {
                "system": "http://hl7.org/fhir/questionnaire-item-control",
                "code": "page",
                "display": "Page"
              }
            ],
            "text": "Page"
          }
        }
      ],
      "item": [
        {
          "linkId": "1.1",
          "text": "ANC ID",
          "type": "string",
          "required": true,
          "maxLength": 8,
          "extension": [
            {
              "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-instruction",
              "valueString": "Unique ANC ID"
            }
          ]
        },
        {
          "linkId": "1.2",
          "text": "First name",
          "type": "string",
          "required": true,
          "maxLength": 30,
          "extension": [
            {
              "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-instruction",
              "valueString": "Given name"
            }
          ]
        },
        {
          "linkId": "1.3",
          "text": "Last name",
          "type": "string",
          "required": true,
          "maxLength": 50,
          "extension": [
            {
              "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-instruction",
              "valueString": "Family name"
            }
          ]
        }
      ]
    },
    {
      "linkId": "2",
      "text": "Page 2",
      "type": "group",
      "extension": [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
          "valueCodeableConcept": {
            "coding": [
              {
                "system": "http://hl7.org/fhir/questionnaire-item-control",
                "code": "page",
                "display": "Page"
              }
            ],
            "text": "Page"
          }
        }
      ],
      "item": [
        {
          "linkId": "2.1",
          "text": "Mobile number",
          "type": "integer",
          "maxLength": 8,
          "required": true,
          "extension": [
            {
              "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-instruction",
              "valueString": "Mobile phone number"
            }
          ]
        },
        {
          "linkId": "2.2",
          "text": "Receive SMS Notifications?",
          "type": "boolean",
          "required": true
        }
      ]
    }
  ]
}
```
[To do]
* How to render a questionnaire from a questionnaire resource
* How to get the questionnaire response
* Definition Based Extraction
* Pre-populate the questionnaire from FHIR Resources
* How to validate the QuestionnaireResponse against the Questionnaire
* How to customise the UI

