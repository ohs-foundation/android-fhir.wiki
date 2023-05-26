There are two specifications that serve as requirements for the library: 

* [FHIR Questionnaire](https://www.hl7.org/fhir/questionnaire.html)
* [Structured Data Capture Specification](http://hl7.org/fhir/uv/sdc/)

In this section, we will provide details on how each requirement in these two specifications is supported by the library.

## FHIR Questionnaire

### Questionnaire item

The following table summarizes the library's support for the key fields in the [questionnaire item element](https://www.hl7.org/fhir/questionnaire-definitions.html#Questionnaire.item).

|                   | Support | Notes                           |
|:------------------|:--------|:--------------------------------|
| linkId            | -       |                                 |
| definition        | Yes     | See [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) |
| code              | No      |                                 |
| prefix            | Yes     |                                 |
| text              | Yes     |                                 |
| type              | Yes     | See [Questionnaire item type](#questionnaire-item-type) |
| enableWhen        | Yes     |                                 |
| enableBehavior    | Yes     |                                 |
| required          | Yes     |                                 |
| repeats           | Yes     |                                 |
| readOnly          | Yes     |                                 |
| maxLength         | Yes     |                                 |
| answerConstraint  | No      |                                 |
| answerValueSet    | Yes     |                                 |
| answerOption      | Yes     |                                 |
| initial           | Yes     |                                 |
| item              | Partial | Items nested under group are supported (see [#726](https://github.com/google/android-fhir/issues/726)); items nested under non-group questions are not yet supported (see [#910](https://github.com/google/android-fhir/issues/910)). |

### Questionnaire item type

The following table summarizes the library's support for [questionnaire item types](https://www.hl7.org/fhir/codesystem-item-type.html).

|Item type          | Support | Notes                                                        |
|:------------------|:--------|:-------------------------------------------------------------|
| Group             | Yes     |                                                              |
| Display           | Yes     |                                                              |
| Question          | Yes     | See sub-types below                                          |
| Boolean           | Yes     |                                                              |
| Decimal           | Yes     |                                                              |
| Integer           | Yes     |                                                              |
| Date              | Yes     |                                                              |
| Date time         | Yes     |                                                              |
| Time              | No      |                                                              |
| String            | Yes     | Rendered as single-line text box                             |
| Text              | Yes     | Rendered as multi-line text box                              |
| Url               | No      |                                                              |
| Choice            | Yes     |                                                              |
| ~~Open Choice~~   | ~~Yes~~ | Deprecated in R5. Use `answerConstraint` instead.            |
| Attachment        | Yes     |                                                              |
| Reference         | No      |                                                              |  
| Quantity          | Yes     |                                                              |

## Structured Data Capture Specification

### Advanced form rendering

This section summarizes the library's support for [advanced form rendering](http://build.fhir.org/ig/HL7/sdc/rendering.html).

#### Text appearance

| Code               | Support | Notes                                                     |
|:-------------------|:--------|:----------------------------------------------------------|
| rendering-style    | No      |                                                           |
| rendering-xhtml    | No      |                                                           |
| displayCatagory    | Yes     | `instructions` code only                                  |
| openLabel          | No      |                                                           |
| hidden             | Yes     |                                                           |
| itemMedia          | Yes     |                                                           |
| itemAnswerMedia    | Yes     |                                                           |

#### Control appearance

| Control appearance | Support | Notes             |
|:-------------------|:--------|:------------------|
| itemControl        | Yes     | See below         |
| choiceOrientation  | Yes     |                   |
| sliderStepValue    | Yes     |                   |
| width              | No      |                   |
| collapsible        | No      |                   |

##### Item control

The [`itemControl`](https://build.fhir.org/ig/HL7/fhir-extensions/ValueSet-questionnaire-item-control.html) extension allows for the selection of a specific control widget for questionnaire items. See [example usage](http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl). Item controls are only compatible with certain questionnaire item types (e.g. drop down item control cannot be applied to boolean type questions). This is listed in the `Compatible item type` column in the following table. Unsupported item controls are omitted in the table below.

| Item control  | Compatible item type | Notes                                         |
|:--------------|:---------------------|:----------------------------------------------|
| Page          | Group                |                                               |
| Fly-over      | Display              |                                               |
| Help-Button   | Display              |                                               |
| Auto-complete	| Choice               | Filter-forward based on inlined answerOptions |
| Drop down	| Choice               | Default for 4 or more answer options          |
| Check-box	| Choice               | Default for repeat answers                    |
| Radio Button	| Choice               | Default for less than 4 answer options        |
| Slider        | Integer              |                                               |

#### Additional display content

| Code               | Support | Notes                                                           |
|:-------------------|:--------|:----------------------------------------------------------------|
| supportLink        | No      |                                                                 |
| choiceColumn	     | No      |                                                                 |
| optionPrefix       | No      |                                                                 |
| valueset-label     | No      |                                                                 |
| entryFormat	     | WIP     | See [#1850](https://github.com/google/android-fhir/issues/1850) |
| shortText          | No      |                                                                 |

#### Other

| Code                     | Support | Notes                              |
|:-------------------------|:--------|:-----------------------------------|
| required                 | Yes     |                                    |
| repeats	           | Yes     |                                    |
| readOnly                 | Yes     |                                    |
| rendering-styleSensitive | No      |                                    |
| optionalDisplay          | No      |                                    |

### Enhanced behavior

This section summarizes the library's support for [form behavior and calculation](http://hl7.org/fhir/uv/sdc/behavior.html).

#### Value constraints

The library supports the following [value constraints](http://hl7.org/fhir/uv/sdc/behavior.html#value-constraints) which limit the allowed values for answers.

| Value constraint   | Support | Notes                              |
|:-------------------|:--------|:-----------------------------------|
| maxLength          | Yes     | See [Questionnaire item support](#questionnaire-item) |    
| minLength	     | Yes     | Support for string inputs          |
| regex              | Yes     |
| minValue	     | Yes     |
| maxValue	     | Yes     |
| minQuantity        | No      |
| maxQuantity        | No      |
| maxDecimalPlaces   | Yes     |
| mimeType	     | No      |
| maxSize            | No      |

#### Choice restriction

The library supports the following [choice restrictions](http://hl7.org/fhir/uv/sdc/behavior.html#choice-restriction). Note some of these are already covered in [Questionnaire item support](#questionnaire-item-support).

| Choice restriction   | Support | Notes                           |
|:---------------------|:--------|:--------------------------------|
| answerOption         | Yes     |                                 |
| answerValueSet       | Yes     |                                 |
| answerExpression     | WIP     | [#1039](https://github.com/google/android-fhir/issues/1039) |
| required             | Yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| repeats              | Yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| readOnly             | Yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| minOccurs            | No      |                                 |                                
| maxOccurs            | No      |                                 |                               
| optionExclusive      | Yes     |                                 |                                 
| unitOption           | No      |                                 |
| unitValueSet         | No      |                                 |
| referenceResource    | No      |                                 |     
| referenceProfile     | No      |                                 |         
| candidateExpression  | WIP     | [#1038](https://github.com/google/android-fhir/issues/1038) |
| lookupQuestionnaire  | No      |                                 |

#### Calculations

| Code                 | Support | Notes                              |
|:---------------------|:--------|:-----------------------------------|
| cqf-library          | No      |                                    |   
| launchContext	       | No      |                                    |
| variable             | No      |                                    | 
| initialExpression    | Yes     |                                    | 
| calculatedExpression | No      |                                    | 
| cqf-calculatedValue  | No      |                                    | 
| cqf-expression       | No      |                                    | 

#### Other control

| Code                 | Support | Notes                              |
|:---------------------|:--------|:-----------------------------------|
| entryMode            | No      |                                    |   
| intial               | Yes     |                                    |
| enableWhen           | Yes     |                                    |
| enableWhenBehavior   | Yes     |                                    |
| enableWhenExpression | Yes     |                                    |
| usageMode            | No      |                                    |
| constraint           | No      |                                    |
| endpoint             | No      |                                    |
| signatureRequired    | No      |                                    |
| ordinalValue         | No      |                                    |
| text                 | No      |                                    |

## Expression extensions

This is the current set of identified expressions that we aim to support via **FHIRPath**. If there are additional extensions, [please create an issue](https://github.com/google/android-fhir/issues) describing the use case.

For examples, see http://build.fhir.org/ig/HL7/sdc/examples.html#using-calculatedexpression-and-variable

| Name                 | Reference                                                                                        | Support | Notes                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------ | ------- | ----------------------------------------------------------- |
| variable             | http://hl7.org/fhir/StructureDefinition/variable                                                 | Yes     |                                                             |  |
| initialExpression    | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-initialExpression.html    | Yes     |                                                             |
| candidateExpression  | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-candidateExpression.html  | WIP     | [#1038](https://github.com/google/android-fhir/issues/1038) |
| answerExpression     | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-answerExpression.html     | Yes     |         |
| calculatedExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-calculatedExpression.html | Yes     |         |
| enableWhenExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-enableWhenExpression.html | Yes     |                                                             |
| cqf-expression       | http://hl7.org/fhir/StructureDefinition/cqf-expression                                           | No      |                                                             |
| launchContext        | http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-launchContext                   | No      | [#1061](https://github.com/google/android-fhir/issues/1061) |
| library              | http://hl7.org/fhir/R4/extension-cqf-library.html                                                | No      | [#1060](https://github.com/google/android-fhir/issues/1060) |