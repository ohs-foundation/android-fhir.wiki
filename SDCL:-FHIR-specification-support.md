There are two specifications that serve as requirements for the library: 

* [FHIR Questionnaire](https://www.hl7.org/fhir/questionnaire.html)
* [Structured Data Capture Specification](http://hl7.org/fhir/uv/sdc/)

In this section, we will provide details on how each requirement in these two specifications is supported by the library.

## FHIR Questionnaire

### Questionnaire item

The following table summarizes the library's support for the key fields in the [questionnaire item element](https://www.hl7.org/fhir/questionnaire-definitions.html#Questionnaire.item).

|                   | Support | Notes                           |
|:------------------|:-------:|:--------------------------------|
| linkId            | NA      |                                 |
| definition        | ✅      | See [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) |
| code              | ⛔️      |                                 |
| prefix            | ✅      |                                 |
| text              | ✅      |                                 |
| type              | ✅      | See [Questionnaire item type](#questionnaire-item-type) |
| enableWhen        | ✅      |                                 |
| enableBehavior    | ✅      |                                 |
| required          | ✅      |                                 |
| repeats           | ✅      |                                 |
| readOnly          | ✅      |                                 |
| maxLength         | ✅      |                                 |
| answerConstraint  | ⛔️      |                                 |
| answerValueSet    | ✅      |                                 |
| answerOption      | ✅      |                                 |
| initial           | ✅      |                                 |
| item              | ⚠️       | Items nested under group are supported (see [#726](https://github.com/google/android-fhir/issues/726)); items nested under non-group questions are not yet supported (see [#910](https://github.com/google/android-fhir/issues/910)). |

### Questionnaire item type

The following table summarizes the library's support for [questionnaire item types](https://www.hl7.org/fhir/codesystem-item-type.html).

|Item type          | Support | Notes                                                        |
|:------------------|:--------|:-------------------------------------------------------------|
| Group             | ✅      |                                                              |
| Display           | ✅      |                                                              |
| Question          | ✅      | See sub-types below                                          |
| Boolean           | ✅      |                                                              |
| Decimal           | ✅      |                                                              |
| Integer           | ✅      |                                                              |
| Date              | ✅      |                                                              |
| Date time         | ✅      |                                                              |
| Time              | ⛔️      |                                                              |
| String            | ✅      | Rendered as single-line text box                             |
| Text              | ✅      | Rendered as multi-line text box                              |
| Url               | ⛔️      |                                                              |
| Choice            | ✅      |                                                              |
| ~~Open Choice~~   | ✅      | Deprecated in R5. Use `answerConstraint` instead.            |
| Attachment        | ✅      |                                                              |
| Reference         | ⛔️      |                                                              |  
| Quantity          | ✅      |                                                              |

## Structured Data Capture Specification

### Advanced form rendering

This section summarizes the library's support for [advanced form rendering](http://build.fhir.org/ig/HL7/sdc/rendering.html).

#### Text appearance

| Code               | Support | Notes                                                     |
|:-------------------|:--------|:----------------------------------------------------------|
| rendering-style    | ⛔️      |                                                           |
| rendering-xhtml    | ⛔️      |                                                           |
| displayCatagory    | ✅      | `instructions` code only                                  |
| openLabel          | ⛔️      |                                                           |
| hidden             | ✅      |                                                           |
| itemMedia          | ✅      |                                                           |
| itemAnswerMedia    | ✅      |                                                           |

#### Control appearance

| Control appearance | Support | Notes             |
|:-------------------|:--------|:------------------|
| itemControl        | ✅      | See below         |
| choiceOrientation  | ✅      |                   |
| sliderStepValue    | ✅      |                   |
| width              | ⛔️      |                   |
| collapsible        | ⛔️      |                   |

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
| supportLink        | ⛔️      |                                                                 |
| choiceColumn	     | ⛔️      |                                                                 |
| optionPrefix       | ⛔️      |                                                                 |
| valueset-label     | ⛔️      |                                                                 |
| entryFormat	     | ⚠️      | See [#1850](https://github.com/google/android-fhir/issues/1850) |
| shortText          | ⛔️      |                                                                 |

#### Other

| Code                     | Support | Notes                              |
|:-------------------------|:--------|:-----------------------------------|
| required                 | ✅      |                                    |
| repeats	           | ✅      |                                    |
| readOnly                 | ✅      |                                    |
| rendering-styleSensitive | ⛔️      |                                    |
| optionalDisplay          | ⛔️      |                                    |

### Enhanced behavior

This section summarizes the library's support for [form behavior and calculation](http://hl7.org/fhir/uv/sdc/behavior.html).

#### Value constraints

The library supports the following [value constraints](http://hl7.org/fhir/uv/sdc/behavior.html#value-constraints) which limit the allowed values for answers.

| Value constraint   | Support | Notes                              |
|:-------------------|:--------|:-----------------------------------|
| maxLength          | ✅      | See [Questionnaire item support](#questionnaire-item) |    
| minLength	     | ✅      | Support for string inputs          |
| regex              | ✅      |
| minValue	     | ✅      |
| maxValue	     | ✅      |
| minQuantity        | ⛔️      |
| maxQuantity        | ⛔️      |
| maxDecimalPlaces   | ✅      |
| mimeType	     | ⛔️      |
| maxSize            | ⛔️      |

#### Choice restriction

The library supports the following [choice restrictions](http://hl7.org/fhir/uv/sdc/behavior.html#choice-restriction). Note some of these are already covered in [Questionnaire item support](#questionnaire-item-support).

| Choice restriction   | Support | Notes                           |
|:---------------------|:--------|:--------------------------------|
| answerOption         | ✅      |                                 |
| answerValueSet       | ✅      |                                 |
| answerExpression     | ✅      |                                 |
| required             | ✅      |                                 |
| repeats              | ✅      |                                 |
| readOnly             | ✅      |                                 |
| minOccurs            | ⛔️      |                                 |                                
| maxOccurs            | ⛔️      |                                 |                               
| optionExclusive      | ✅      |                                 |                                 
| unitOption           | ⛔️      |                                 |
| unitValueSet         | ⛔️      |                                 |
| referenceResource    | ⛔️      |                                 |     
| referenceProfile     | ⛔️      |                                 |         
| candidateExpression  | ✅      |                                 |
| lookupQuestionnaire  | ⛔️      |                                 |

#### Calculations

| Code                 | Support | Notes                              |
|:---------------------|:--------|:-----------------------------------|
| cqf-library          | ⛔️      |                                    |   
| launchContext	       | ⛔️      |                                    |
| variable             | ⛔️      |                                    | 
| initialExpression    | ✅      |                                    | 
| calculatedExpression | ⛔️      |                                    | 
| cqf-calculatedValue  | ⛔️      |                                    | 
| cqf-expression       | ⛔️      |                                    | 

#### Other control

| Code                 | Support | Notes                              |
|:---------------------|:--------|:-----------------------------------|
| entryMode            | ⛔️      |                                    |   
| intial               | ✅      |                                    |
| enableWhen           | ✅      |                                    |
| enableWhenBehavior   | ✅      |                                    |
| enableWhenExpression | ✅      |                                    |
| usageMode            | ⛔️      |                                    |
| constraint           | ⛔️      |                                    |
| endpoint             | ⛔️      |                                    |
| signatureRequired    | ⛔️      |                                    |
| ordinalValue         | ⛔️      |                                    |
| text                 | ⛔️      |                                    |

## Expression extensions

This is the current set of identified expressions that we aim to support via **FHIRPath**. If there are additional extensions, [please create an issue](https://github.com/google/android-fhir/issues) describing the use case.

For examples, see http://build.fhir.org/ig/HL7/sdc/examples.html#using-calculatedexpression-and-variable

| Name                 | Reference                                                                                        | Support | Notes                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------ | ------- | ----------------------------------------------------------- |
| variable             | http://hl7.org/fhir/StructureDefinition/variable                                                 | ✅      |                                                             |  |
| initialExpression    | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-initialExpression.html    | ✅      |                                                             |
| candidateExpression  | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-candidateExpression.html  | ⚠️      | [#1038](https://github.com/google/android-fhir/issues/1038) |
| answerExpression     | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-answerExpression.html     | ✅      |         |
| calculatedExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-calculatedExpression.html | ✅      |         |
| enableWhenExpression | http://build.fhir.org/ig/HL7/sdc/StructureDefinition-sdc-questionnaire-enableWhenExpression.html | ✅      |                                                             |
| cqf-expression       | http://hl7.org/fhir/StructureDefinition/cqf-expression                                           | ⛔️      |                                                             |
| launchContext        | http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-launchContext                   | ⛔️      | [#1061](https://github.com/google/android-fhir/issues/1061) |
| library              | http://hl7.org/fhir/R4/extension-cqf-library.html                                                | ⛔️      | [#1060](https://github.com/google/android-fhir/issues/1060) |