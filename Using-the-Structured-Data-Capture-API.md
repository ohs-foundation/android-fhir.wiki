## Introduction
This library is a partial implementation of the Structured Data Capture FHIR IG on Android. It includes the UI components and APIs to capture healthcare data using FHIR questionnaires. The library offers a number of benefits to implementers looking to build FHIR compliant solutions:

1. Advanced questionnaires including enabling of questions and groups based on complex logic, drop-downs driven by answers to other questions
2. Support for populating questionnaires from existing clinical data based on the current patient, encounter via [Expression Based Population](http://build.fhir.org/ig/HL7/sdc/populate.html#exp-pop)
3. Support for extracting data elements from a completed QuestionnaireResponse to generate other FHIR resources such as Observations, Conditions, Allergies etc via [Definition Based Extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-extract)

## Authoring FHIR Questionnaires
There are a number of existing tools that can be used to author FHIR Questionnaires. The FHIR website has a list of tools including https://lhcforms.nlm.nih.gov/

## Common SDC Examples
All of these examples and others are available within the SDC Gallery App. If you would like to contribute other examples please reach out.

### Questionnaire with different form item controls
Using the FHIR SDC specification it is possible to author advanced Questionnaires that can be rendered as forms for data input within an application. The following Questionnaire shows the following controls:

* Drop down lists
* Auto-complete (filter forward)
* enableWhen logic

NOTE: Currently all answerOptions[] should be inlined. In upcoming releases, contained and locally stored expanded valueSets will be supported

```


```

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
            },
            {
              "url": "http://hl7.org/fhir/StructureDefinition/maxValue",
              "valueInteger": 200000
            },
            {
              "url": "http://hl7.org/fhir/StructureDefinition/minValue",
              "valueInteger": 10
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

### Definition Based Extraction

