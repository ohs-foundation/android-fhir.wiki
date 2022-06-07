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
| definition        | yes     | See [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) |
| code              | no      |                                 |
| prefix            | yes     |                                 |
| text              | yes     |                                 |
| type              | yes     | See [Questionnaire item type](#questionnaire-item-type) |
| enableWhen        | yes     |                                 |
| enableBehavior    | yes     |                                 |
| required          | yes     |                                 |
| repeats           | yes     |                                 |
| readOnly          | yes     |                                 |
| maxLength         | yes     |                                 |
| answerConstraint  | no      |                                 |
| answerValueSet    | yes     |                                 |
| answerOption      | yes     |                                 |
| initial           | yes     |                                 |
| item              | no      | [#910](https://github.com/google/android-fhir/issues/910) |


### Questionnaire item type

The following table summarizes the library's support for [questionnaire item types](https://www.hl7.org/fhir/codesystem-item-type.html).

|Item type          | Support | Notes                           |
|:------------------|:--------|:--------------------------------|
| Group             | yes     |                                 |
| Display           | yes     |                                 |
| Question          | yes     | See sub-types below             |
| Boolean           | yes     |                                 |
| Decimal           | yes     |                                 |
| Integer           | yes     |                                 |
| Date              | yes     |                                 |
| Date time         | yes     |                                 |
| Time              | no      |                                 |
| String            | yes     | Rendered as single-line text box|
| Text              | yes     | Rendered as multi-line text box |
| Url               | no      |                                 |
| Choice            | yes     | Can be single or multi-selection depending on use of repeats |
| Open Choice       | yes     | Enables a single-selection OR other value (entered as a string) |
| Attachment        | no      |                                 |
| Reference         | no      |                                 |  
| Quantity          | yes     |                                 |

## Structured Data Capture Specification

### Advanced form rendering

The library supports the following [advanced form rendering](http://build.fhir.org/ig/HL7/sdc/rendering.html) options.

#### Text appearance

Not currently supported.

#### Control appearance

| Control appearance | Support | Notes             |
|:-------------------|:--------|:------------------|
| itemControl        | Yes     | See below         |
| choiceOrientation  | Yes     |                   |
| sliderStepValue    | No      |                   |
| width              | No      |                   |
| collapsible        | No      |                   |

The [`itemControl`](https://build.fhir.org/codesystem-questionnaire-item-control.html) extension allows for the selection of a specific control widget for questionnaire items. See [example usage](http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl). Please note that item controls are only compatible with certain questionnaire item types (e.g. drop down item control cannot be applied to boolean type questions). This is listed in the `Compatible item type` column in the following table. Unsupported item controls are omitted in the table below.

| Item control  | Compatible item type | Notes                                         |
|:--------------|:---------------------|:----------------------------------------------|
| Page          | Group                |                                               |
| Auto-complete	| Choice               | Filter-forward based on inlined answerOptions |
| Drop down	| Choice               | Default for 4 or more answer options          |
| Check-box	| Choice               | Default for repeat answers                    |
| Radio Button	| Choice               | Default for less than 4 answer options        |
| Slider        | Integer              | WIP                                           |

#### Additional display content

Not currently supported.

#### Other

### Enhanced behavior

Not currently supported.

#### Value constraints

The library supports the following [value constraints](http://build.fhir.org/ig/HL7/sdc/behavior.html#value-constraints) which limit the allowed values for answers.

| Value constraint   | Support | Notes                              |
|:-------------------|:--------|:-----------------------------------|
| maxLength          | yes     | See [Questionnaire item support](#questionnaire-item) |    
| minLength	     | yes     | Support for string inputs          |
| regex              | yes     |
| minValue	     | yes     |
| maxValue	     | yes     |
| minQuantity        | no      |
| maxQuantity        | no      |
| maxDecimalPlaces   | no      |
| mimeType	     | no      |
| maxSize            | no      |

#### Choice restriction

The library supports the following [choice restrictions](http://build.fhir.org/ig/HL7/sdc/behavior.html#choice-restriction). Note some of these are already covered in [Questionnaire item support](#questionnaire-item-support).

| Choice restriction   | Support | Notes                           |
|:---------------------|:--------|:--------------------------------|
| answerOption         | yes     |                                 |
| answerValueSet       | WIP     | Working on contains and reference to ValueSet resource (add issues)
| answerExpression     | no      |             
| required             | yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| repeats              | yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| readOnly             | yes     | See [Questionnaire item support](#questionnaire-item-support)   |
| minOccurs            | no      |                                
| maxOccurs            | no      |                               
| optionExclusive      | no      |                                 
| unitOption           | no      |
| unitValueSet         | no      |
| referenceResource    | no      |     
| referenceProfile     | no      |         
| candidateExpression  | no      |
| lookupQuestionnaire  | no      |

#### Calculations

#### Other control

## Expression extensions

This is the current set of identified expressions that we aim to support via **FHIRPath**. If there are additional extensions, [please create an issue](https://github.com/google/android-fhir/issues) describing the use case.

For examples, see http://build.fhir.org/ig/HL7/sdc/examples.html#using-calculatedexpression-and-variable

| Name | URL| Implemented | Issue
|--|--|--|--| 
| variable | http://hl7.org/fhir/StructureDefinition/variable | no | [#1059](https://github.com/google/android-fhir/issues/1059) | 
initialExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-initialExpression.html | no | [#1033](https://github.com/google/android-fhir/issues/1033) |
candidateExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-candidateExpression.html | no | [#1038](https://github.com/google/android-fhir/issues/1038) |
answerExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-answerExpression.html | no | [#1039](https://github.com/google/android-fhir/issues/1039) |
calculatedExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-calculatedExpression.html | no | [#971](https://github.com/google/android-fhir/issues/971) |
enableWhenExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-enableWhenExpression.html | no | [#819](https://github.com/google/android-fhir/issues/819) |
cqf-expression | http://hl7.org/fhir/StructureDefinition/cqf-expression | no | N/A |
launchContext | http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-launchContext | no | [#1061](https://github.com/google/android-fhir/issues/1061) |
library | http://hl7.org/fhir/R4/extension-cqf-library.html | no | [#1060](https://github.com/google/android-fhir/issues/1060) |

## Other extensions
* Hidden / Yes
* entryFormat / No
* optionPrefix / No
