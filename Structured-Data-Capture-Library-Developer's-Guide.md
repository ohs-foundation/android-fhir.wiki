# Introduction
The _Structured Data Capture Library_ implements the HL7 [Structured Data Capture](http://build.fhir.org/ig/HL7/sdc/) Implementation Guide on Android. It makes it easy to build Android applications that capture and process healthcare data using [FHIR Questionnaires](http://hl7.org/fhir/R4/questionnaire.html).

Previously, to build an Android application collecting healthcare data, developers needed to spend a lot of time building the questionnaire UI, which is often tightly coupled with the application's business logic. With the Structured Data Capture Library, developers can use FHIR Questionnaires to dynamically generate Android UI at runtime. This approach offers a number of benefits:

1. **Higher developer velocity** With the library handling the questionnaire UI, developers are free to focus on building high quality healthcare applications, instead of fixing UI bugs.
2. **More consistent UX** The library will make sure widgets and components in questionnaires always behave the same way. This provides the application users a more consistent experience within the same questionnaire, across different questionnaires, and even across different applications.
3. **Higher data quality** Healthcare applications leveraging FHIR Questionnaires developed by industry experts will collect better data. Developers no longer need to act like questionnaire designers.
4. **Less coupling, more flexibility** The separation of the business logic (the questionnaire) and the UI code (the library) makes it much easier to make changes. Changing a questionnaire becomes a matter of redeploying a questionnaire resource rather than rewriting part of the application.
5. **More up-to-date UI** The library keeps up to date with [Google Material](https://material.io/).
6. **More advanced features** The library implements advanced rendering and form behaviors such as skip-logic, pagination, runtime validation and multi-language support. 
7. **Better FHIR integration** [Data extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html) converts data collected using FHIR Questionnaires to other FHIR resources (e.g. Patient); [questionnaire population](http://build.fhir.org/ig/HL7/sdc/populate.html) uses existing FHIR resources to prefill the questionnaire. These two processes make the data collected using FHIR Questionnaires meaningful in clinical workflows, allowing more advanced use cases to emerge.

~~1. Advanced questionnaires including enabling of questions and groups based on complex logic, drop-downs driven by answers to other questions
2. Support for populating questionnaires from existing clinical data based on the current patient, encounter via [Expression Based Population](http://build.fhir.org/ig/HL7/sdc/populate.html#exp-pop)
3. Support for extracting data elements from a completed QuestionnaireResponse to generate other FHIR resources such as Observations, Conditions, Allergies etc via [Definition Based Extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-extract)~~

# Getting started

## Add the Structured Data Capture Library to your project
To get started with the **Structured Data Capture Library** in your project, add the following dependency to your app's `build.gradle` file. 

```
dependencies {
    implementation 'com.google.android.fhir:data-capture:0.1.0-alpha05'
}
```

Once you’ve added the dependencies and synchronized your Gradle project, the next step is to build a questionnaire screen.

## Prepare a questionnaire

## Add a `QuestionnaireFragment`

The following code snippet renders a questionnaire using a FHIR Questionnaire resource and an optional questionnaire response resource.

```
if (savedInstanceState == null) {
    val fragment = QuestionnaireFragment()
    fragment.arguments = bundleOf(
        QuestionnaireFragment.EXTRA_QUESTIONNAIRE_JSON_STRING to questionnaireJsonString
        QuestionnaireFragment.EXTRA_QUESTIONNAIRE_RESPONSE_JSON_STRING to
            questionnaireResponseJsonString
    )

    supportFragmentManager.commit {
        add(R.id.container, fragment, QUESTIONNAIRE_FRAGMENT_TAG)
    }
}
```

## Large FHIR Questionnaires
In Android, the memory allocated for async binder is 512KB. For large FHIR Questionnaire resources, you should stream a JSON encrypted questionnaire using `EXTRA_QUESTIONNAIRE_JSON_URI`. You should either provide `EXTRA_QUESTIONNAIRE_JSON_URI` or `EXTRA_QUESTIONNAIRE_JSON_STRING`. If both extras are presented, `EXTRA_QUESTIONNAIRE_JSON_STRING` will be ignored.


## Localization
The library will attempt to find translations in the questionnaire that match Android's system default locale. However, if you intend to use a custom locale for the questionnaire, you can use `Locale.setDefault` method to override the system default.

## Customization
1. Dimensions defined in values/dimens.xml belonging to the SDC library can be overridden by defining `<dimen tools:override="true" name="item_name_in_SDC">"any_value"</dimen>` in the application values/dimens.xml file.

## Defining custom widgets
in order to use custom widgets for questionnaires, you can provide your own implementation of `QuestionnaireItemViewHolderFactory` by overriding `getCustomQuestionnaireItemViewHolderFactoryMatchers`. 

[Todo: add code snippet]

* First, create a layout file and use a `QuestionnaireItemViewHolderFactory` that references the layout file. This is where the behavior of the widget is implemented. [See code sample](https://github.com/google/android-fhir/blob/master/datacapturegallery/src/main/java/com/google/android/fhir/datacapture/gallery/CustomNumberPickerFactory.kt)
* Secondly, create a `QuestionnaireItemViewHolderFactoryMatcher` that matches a questionnaire item to the custom widget. This logic will be called to determine if the custom widget should be used during the rendering of a questionnaire. 
* Finally, override `getCustomQuestionnaireItemViewHolderFactoryMatchers` and add your fragment to the UI as above.

### Common usage examples 
_This section is under construction_

* **Create a Questionnaire UI**
    * Pre-fill
    * Example controls
    * _Pagination_
* **Collect a questionnaire response**
    * Show field level validations (displaying error messages)
    * Optionally running validation on submission (validation API WIP)
    * Get QuestionnaireResponse from the library
* **(Optional) Extract responses to FHIR resources**
    * _DefinitionBased_
    * _StructureMap_

# FHIR specification support
The Structured Data Capture Library supports the [FHIR Questionnaire resource](https://www.hl7.org/fhir/questionnaire.html) and the [Structured Data Capture Specification](http://build.fhir.org/ig/HL7/sdc/index.html). Details are listed in the following sections.

## FHIR Questionnaire

### Questionnaire item support
The following table summarizes the support for the key fields in the questionnaire item element (see [http://build.fhir.org/questionnaire.html](http://build.fhir.org/questionnaire.html) for details).

|                   | Support | Notes                           |
|:------------------|:--------|:--------------------------------|
| linkId            | -       |                                 |
| definition        | yes     | See also [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) |
| code              | no      |                                 |
| prefix            | yes     |                                 |
| text              | yes     |                                 |
| type              | yes     | See [Questionnaire item type support](#questionnaire-item-type-support)  |
| enableWhen        | yes     |                                 |
| enableBehavior    | yes     |                                 |
| required          | yes     |                                 |
| repeats           | yes     |                                 |
| readOnly          | yes     |                                 |
| maxLength         | yes     |                                 |
| answerConstraint  | no      |                                 |
| answerValueSet    | WIP     |                                 |
| answerOption      | yes     |                                 |
| initial           | yes     |                                 |
| item              | no      | Nested items                    |


### Questionnaire item type support
The following table summarizes the library's support for questionnaire item types (see https://www.hl7.org/fhir/valueset-item-type.html for the value set expansion). To use these types, populate the type field within the questionnaire item.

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
| Reference         | no      | Rarely rendered as an actual widget  
| Quantity          | yes     |                                 |


## Structured Data Capture Specification

### Questionnaire item control support
Amongst SDC advanced rendering extensions (see http://build.fhir.org/ig/HL7/sdc/rendering.html), we provide limited support for `itemControl` extensions (see http://hl7.org/fhir/R4/valueset-questionnaire-item-control.html and https://build.fhir.org/codesystem-questionnaire-item-control.html for the value set expansion) which allows for the selection of a specific control widget for questionnaire items. See example usage: http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl. Please note that item controls are only compatible with certain questionnaire item types (e.g. drop down item control cannot be applied to boolean type questions). This is listed in the `Compatible item type` column in the following table. Unsupported item controls are omitted in the table below.

|Item control   | Compatible item type | Notes                              |
|:--------------|:---------------------|:-----------------------------------|
| Page          | Group     |                                               |
| Auto-complete	| Choice    | Filter-forward based on inlined answerOptions |
| Drop down	| Choice    | Default for 4 or more answer options          |
| Check-box	| Choice    | Default for repeat answers                    |
| Radio Button	| Choice    | Default for less than 4 answer options        |
| Slider        | Integer   | WIP                                           |

### Value constraint support
The library supports the following value constraints which limit the allowed values for answers. See http://build.fhir.org/ig/HL7/sdc/behavior.html#value-constraints for more details and example usage.

|Value constraint    | Support | Notes                              |
|:-------------------|:--------|:-----------------------------------|
| maxLength          | yes     | Support for string inputs. This is a core element  in Questionnaire.    
| minLength	     | yes     | Support for string inputs          |
| regex              | yes     |
| minValue	     | yes     |
| maxValue	     | yes     |
| minQuantity        | no      |
| maxQuantity        | no      |
| maxDecimalPlaces.  | no      |
| mimeType	     | no      |
| maxSize            | no      |


### Choice Restriction support
See http://build.fhir.org/ig/HL7/sdc/behavior.html#choice-restriction

|Choice restriction    | Support | Notes                           |
|:---------------------|:--------|:--------------------------------|
| answerOption         | yes     |                                 |
| answerValueSet       | WIP     | Working on contains and reference to ValueSet resource (add issues)
| answerExpression     | no      |             
| required             | yes     | Core element in Questionnaire   |
| repeats              | yes     | Core element in Questionnaire   |
| readOnly             | WIP     | Core element in Questionnaire   |
| minOccurs            | no      |                                
| maxOccurs            | no      |                               
| optionExclusive      | no      |                                 
| unitOption           | no      |
| unitValueSet         | no      |
| referenceResource    | no      |     
| referenceProfile     | no      |         
| candidateExpression  | no      |
| lookupQuestionnaire  | no      |                    


### Other extensions
* Hidden / Yes
* choice orientation (for itemLayout) / WIP
* entryFormat / No
* optionPrefix / No

### Extraction/Population
The SDC library provides support for data extraction (transforming questionnaire responses to FHIR resources, http://build.fhir.org/ig/HL7/sdc/extraction.html) and questionnaire population (transforming FHIR resources to questionnaire responses for prefilling questionnaires, see http://build.fhir.org/ig/HL7/sdc/populate.html).

There are three questionnaire population mechanisms: Observation-based population, Expression-based population, and StructureMap-based population. There are three corresponding data extraction mechanisms that are the reverse processes of the population mechanisms: Observation-based extraction, Definition-based extraction, and StructureMap-based extraction. The following table lists the corresponding population/extraction mechanisms on the same row and indicates the library's support.

| Population mechanism         | Extraction mechanism          | Support    |
|:-----------------------------|:------------------------------|:-----------|
| Observation-based population | Observation-based extraction  | no         |
| Expression-based population  | Definition-based extraction   | yes        |
| StructureMap-based population| StructureMap-based extraction | yes (StructureMap-based population planned)

To use population/extraction, see the `ResourceMapper` class in the `com.google.android.fhir.datacapture.mapping` package and the test cases.

# Other relevant features

| Feature/Extensions     | Notes                                             |
|:-----------------------|:--------------------------------------------------|
| Prefill questionnaire  | Provide an optional questionnaire response to the library in order to pre-fill the questionnaire in the UI. This is normally used together with questionnaire population.                     
| Language extension support	| Provide translations for questionnaires      
| Custom widgets	       | Implement custom widgets for specific questionnaire items (e.g. bar code widget) that are not supported by the library, or to override the default widget provided by the library           
| Validator API (WIP)	   | Validate a QuestionnaireResponse conforms to the Questionnaire it is linked to                                            
