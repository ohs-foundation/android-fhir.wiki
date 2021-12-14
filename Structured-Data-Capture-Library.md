# Introduction
The _Structured Data Capture Library_ implements the HL7 [Structured Data Capture](http://build.fhir.org/ig/HL7/sdc/) Implementation Guide on Android. It makes it easy to build Android applications that capture and process healthcare data using [FHIR Questionnaires](https://www.hl7.org/fhir/questionnaire.html).

To build an Android application collecting healthcare data, developers need to spend time and effort in building the questionnaire UI. In the MVVM (Model—View—View Model) pattern (see [recommended app architecture](https://developer.android.com/jetpack/guide#recommended-app-arch)), the three UI componenets — the view, the view model, and the model — need to be built for each questionnaire to be developed. This process can be extremely time-consuming and error-prone, impacting development velocity and product quality.

| [[sdc-lib-intro-1.png]] | 
|:--:| 
| Figure 1: The view, the view mode, and the model need to be built for each questionnaire |

The emergence of FHIR Questionnaires provides an opportunity to streamline the development process. With the Structured Data Capture Library, there is no longer any need to write UI code to build questionnaire UI. Developers can use the library to dynamically generate questionnaire UI for FHIR questionnaires at runtime.

| [[sdc-lib-intro-2.png]] | 
|:--:| 
| Figure 2: The Structured Data Capture Library generates the UI components at run time (in dashed boxes), reducing the development effort required |

This approach offers a number of benefits:

1. **Higher developer velocity** With the library generating the questionnaire UI, developers are free to focus on building high quality healthcare applications, instead of fixing UI bugs.
2. **More consistent UX** The library will make sure widgets and components in questionnaires always behave the same way. This provides the application users a more consistent experience within the same questionnaire, across different questionnaires, and even across different applications using the library.
3. **Higher data quality** App developers are freed from the responsibility of building questionnaires (a skill set not typically found amongst app developers). Instead, questionnaire designers and healthcare data experts can focus on building the best questionnaires to collect high quality data. 
4. **Less coupling, more flexibility** The separation of the business logic (the questionnaire) and the UI code (the library) makes it much easier to make changes. If a change is necessary, it becomes a matter of redeploying a FHIR questionnaire resource instead of rewriting part of the application and making a new release.
5. **More up-to-date UI** The library keeps up to date with [Google Material](https://material.io/).
6. **More advanced features** The library implements advanced rendering and form behaviors such as skip-logic, pagination, runtime validation and multi-language support as outlined in the [SDC IG](http://build.fhir.org/ig/HL7/sdc/).
7. **Better FHIR integration** [Data extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html) is the process that converts data collected using FHIR Questionnaires to other FHIR resources (e.g. Patient); [questionnaire population](http://build.fhir.org/ig/HL7/sdc/populate.html) is the process that uses existing FHIR resources to prefill questionnaires. These two processes make the data collected using FHIR Questionnaires meaningful and useful in clinical workflows, giving rise to more advanced use cases.

Continue to the next section to start using the Structured Data Capture Library.

# Getting started

To get started, you need an Android Studio project first. If you are new to Android, start with the [Build Your First App](https://developer.android.com/training/basics/firstapp) tutorial. The rest of this document assumes familiarity with the fundamentals of Android development.

TODO: Add Android Studio and Android API level requirements.

## Add the Structured Data Capture Library

Once you have set up your project in Android Studio, you can add the Structured Data Capture Library to your app by adding the following dependency in your app's `build.gradle` file. 

```
dependencies {
  implementation("com.google.android.fhir:data-capture:0.1.0-alpha05")
}
```

Once this is done and you have synchronized your Gradle project, the next step is to build a questionnaire screen.

## Prepare the questionnaire

A [FHIR Questionnaire](https://www.hl7.org/fhir/questionnaire.html) is a structured set of questions for collecting data from the end users.  It is the fundamental data structure used by the Structured Data Capture Library. Before we create a questionnaire screen, we need to decide what questions to ask, what answers are permitted for these questions, and how the questions are rendered. These decisions can be recorded in a FHIR Questionnaire.

There are a number of web-based tools for building FHIR Questionnaires, such as the [LHC Form Builder](https://lhcformbuilder.nlm.nih.gov/). However, for demo purposes, we will be using a simple example from HL7's [examples](https://www.hl7.org/fhir/questionnaire-examples.html). Please go ahead and download the [Real-world lifelines questionnaire (fictively taken from the patient)](https://www.hl7.org/fhir/questionnaire-example-f201-lifelines.html) ([raw JSON](https://www.hl7.org/fhir/questionnaire-example-f201-lifelines.json)). You are also welcome to use your own FHIR Questionnaire if you already have one.

Next, create a new folder `src/main/assets` in your app's module and place the JSON file inside the new folder.

## Display the questionnaire

`QuestionnaireFragment` is the main interface of the Structured Data Capture Library for displaying FHIR Questionnaires. You need to place a `QuestionnaireFragment` in your activity or fragment whenever you want to display a questionnaire. To do so, use the following code to create and configure the `QuestionnaireFragment` first:

```
// Create the QuestionnaireFragment
val fragment = QuestionnaireFragment()

// Read the questionnaire
val questionnaireJsonString = application.assets.open("questionnaire-example-f201-lifelines.json").bufferedReader().use { it.readText() }

// Set the questionnaire for the fragment
fragment.arguments = bundleOf(
  QuestionnaireFragment.EXTRA_QUESTIONNAIRE_JSON_STRING to questionnaireJsonString
)
```

In the code above, the JSON of the FHIR Questionnaire is loaded from the asset file we created in the previous section. In a real application, the JSON can be loaded from a file, a database, the network, or even hardcoded, depending on your use case.

> NOTE: reading from a file is disk I/O and should be handled asynchronously in a real application, e.g. by using [coroutines](https://developer.android.com/kotlin/coroutines).

Now that the `QuestionnaireFragment` is created and configured, you can [add it to your activity](https://developer.android.com/guide/fragments/create#add-programmatic), or [add it to a parent fragment](https://developer.android.com/guide/fragments/fragmentmanager#access).

Now run your app, and you should see the example questionnaire displayed in your app.

## Collect the questionnaire response

Once the user has finished filling out the questionnaire, we need to collect the questionnaire response. This can be done using the code below (e.g., when the user clicks a button to submit the questionnaire):

```
val questionnaireFragment =
  childFragmentManager.findFragmentByTag(QUESTIONNAIRE_FRAGMENT_TAG) as
    QuestionnaireFragment
val questionnaireResponse = questionnaireFragment.getQuestionnaireResponse()
```

The return value is a [FHIR QuestionnaireResponse](http://www.hl7.org/fhir/questionnaireresponse.html), which is a structured set of answers to the questions in the corresponding FHIR Questionnaire. More specifically, it is an instance of `org.hl7.fhir.r4.model.QuestionnaireResponse`, a class in [HAPI FHIR Structures](https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-structures-r4/) library which is used as the in-memory data model for FHIR resources in the SDK. As with the other data model classes in HAPI FHIR Structures, the `QuestionnaireResponse` class reflects the structure of the FHIR resource and is easy to work with, but you can [learn more](https://hapifhir.io/hapi-fhir/docs/model/working_with_resources.html) about working with these resource classes in HAPI FHIR Structures.

# QuestionnaireFragment

In the previous section we have seen how to use the `QuestionnaireFragment`, the main interface of the Structured Data Capture Library, to display a questionnaire in your Android app. In this section, we will discuss in more detail how to work with `QuestionnaireFragment`.

## Pass questionnaire

We have seen how to pass a questionnaire to the `QuestionnaireFragment` using a `Bundle` object. However, this approach is only suitable for questionnaires of size up to a few KB (read [more](https://developer.android.com/guide/components/activities/parcelables-and-bundles)). For large FHIR Questionnaire resources, you should provide a content URI instead of the actual questionnaire JSON to the `QuestionnaireFragment` to avoid crashing the application.

You may acquire or construct the URI in a number of ways depending on the source of your data. However, if you are using an asset file, you may wish to look at the following example that creates a URI from an asset file path:

```
/** Returns a [Uri] pointing to a temporary file containing the content of the asset file with [filename]. */
private suspend fun createUri(filename: String) =
  withContext(backgroundContext) {
    val application = getApplication<Application>()
    val outputFile = File(application.externalCacheDir, filename)
    application.assets.open(filename).use { inputStream ->
      outputFile.outputStream().use { outputStream -> IOUtils.copy(inputStream, outputStream) }
    }
    Uri.fromFile(outputFile)
  }
```

In order to use the URI, use `EXTRA_QUESTIONNAIRE_JSON_URI` instead of `EXTRA_QUESTIONNAIRE_JSON_STRING` while passing arguments to `QuestionnaireFragment`:

```
// Set the questionnaire for the fragment
fragment.arguments = bundleOf(
  QuestionnaireFragment.EXTRA_QUESTIONNAIRE_JSON_URI to questionnaireJsonUri
)
```

You should provide one of `EXTRA_QUESTIONNAIRE_JSON_STRING` and `EXTRA_QUESTIONNAIRE_JSON_URI` in the arguments for `QuestionnaireFragment`. If neither is provided, an `IllegalStateException` will be thrown. If both are provided, `EXTRA_QUESTIONNAIRE_JSON_URI` will take precedence and `EXTRA_QUESTIONNAIRE_JSON_STRING` will be ignored.

## Pass questionnaire response

We have already discussed how to collect the questionnaire response after the user fills out the questionnaire. If the user wishes to edit the response, however, we need to provide a way for the questionnaire to be displayed with previously provided answers. This can be done by passing the questionnaire response to the `QuestionnaireFragment`.

```
// Set the questionnaire and the questionnaire response for the fragment
fragment.arguments = bundleOf(
  QuestionnaireFragment.EXTRA_QUESTIONNAIRE_JSON_STRING to questionnaireJsonString
  QuestionnaireFragment.EXTRA_QUESTIONNAIRE_RESPONSE_JSON_STRING to questionnaireResponseJsonString
)
```

Similar to large questionnaires, large questionnaire responses should not be passed directly to the `QuestionnaireFragment`. Instead, a URI should be provided using `EXTRA_QUESTIONNAIRE_RESPONSE_JSON_URI`.

You should provide at most one of `EXTRA_QUESTIONNAIRE_RESPONSE_JSON_STRING` and `EXTRA_QUESTIONNAIRE_RESPONSE_JSON_URI` in the arguments for `QuestionnaireFragment`. If both are provided, `EXTRA_QUESTIONNAIRE_RESPONSE_JSON_URI` will take precedence and `EXTRA_QUESTIONNAIRE_RESPONSE_JSON_STRING` will be ignored.

## Summary

The following table sums up the `extras` for passing data to `QuestionnaireFragment`:

|          | Questionnaire                   | Questionnaire Response                   |
| :------: | :-----------------------------: | :--------------------------------------: |
| Raw JSON | EXTRA_QUESTIONNAIRE_JSON_STRING | EXTRA_QUESTIONNAIRE_RESPONSE_JSON_STRING |
| URI      | EXTRA_QUESTIONNAIRE_JSON_URI    | EXTRA_QUESTIONNAIRE_RESPONSE_JSON_URI    |

# Validate questionnaire response

The Structured Data Capture Library provides an API (WIP) to validate a FHIR QuestionnaireResponse resource against the FHIR Questionnaire resource it is answering. See below:

```
val validationResult = QuestionnaireResponseValidator.validate(questionnaire, questionnaireResponse, context)
```

# Map questionnaire response to FHIR resource

The ability to map FHIR QuestionnaireResponses to other FHIR resources (and back) allows the strcutured data capture process to be more tightly integrated with clinical workflows.

For example, the application may generate a FHIR Patient from a FHIR QuestionnaireResponse to a patient registration questionnaire. The FHIR Patient can then be used by the rest of the application as an actual patient, instead of a set of answers. This process of mapping FHIR QuestionnaireResponses to other FHIR resources is called [data extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html).

Conversely, in order to allow the user to edit an existing patient, the application may create a FHIR QuestionnaireResponse from an existing FHIR Patient, and pre-fill the patient registration questionnaire with it. This process of mapping FHIR resources to FHIR QuestionnaireResponses is called [questionnaire population](http://build.fhir.org/ig/HL7/sdc/populate.html).

The following table illustrates how these two processes allows the Strcutured Data Capture Library to be integrated with the application.

| [[sdc-lib-workflow.png]] | 
|:--:| 
| Figure 3: The Strcutured Data Capture Library workflow including data extraction and qustionnaire population |

> NOTE: The [SDC IG](http://build.fhir.org/ig/HL7/sdc/) describes a comprehensive [workflow](http://build.fhir.org/ig/HL7/sdc/workflow.html) in a client-server architecture. The workflow supported by the Structured Data Capture Library in the Android FHIR SDK is analogous to that in the SDC IG. However, all operations in the library are offline operations that do not depend on any backend server. This allows us to make some simplifications. But meanwhile, the operations in the library might not be exactly the same as the corresponding operations in the SDC IG.

In the previouse sections, we discussed UI generation and response mapping (both handled by `QuestionnaireFragment`). In the rest of this section, We will discuss data extraction and questionnaire population.

## Data extraction

There are three mechanism of data extraction:

| Mechanism                                                                                                     | Support |
| :------------------------------------------------------------------------------------------------------------ | :------ |
| [Observation-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#observation-based-extraction) | no      |
| [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction)   | yes     |
| [StructureMap-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) | yes     |

The key API for both data extraction and questionnaire population is the [`ResourceMapper`](https://github.com/google/android-fhir/blob/master/datacapture/src/main/java/com/google/android/fhir/datacapture/mapping/ResourceMapper.kt) class. Use the following code to extract FHIR resources from a questionnaire response:

```
val bundle = ResourceMapper.extract(context, questionnaire, questionnaireResponse)
```

The `context` parameter is the Android application context that provides any configurations that might be needed for the extraction process. The `questionnaire` is required because the questionnaire includes mapping information. `questionnaireResponse` contains the actual answers to the questions in the questionnaire.

The return value of the API is a FHIR `Bundle` because multiple FHIR resources may be generated by the extraction process.

The `extract` API will select the extraction mechanism based on the questionnaire. If the questionnaire is set up for Definition-based extraction, the API will use Definition-based extraction; if the questionnaire is set up for StructureMap-based extraction, the API will use StructureMap-based extraction. If the questionnaire is set up for both, the API will use Definition-based extraction.

## Questionnaire population

There are three mechanism of questionnaire population:

| Mechanism                                                                                                     | Support    |
| :------------------------------------------------------------------------------------------------------------ |:-----------|
| [Observation-based population](http://build.fhir.org/ig/HL7/sdc/populate.html#observation-based-population)   | no         |
| [Expression-based population](http://build.fhir.org/ig/HL7/sdc/populate.html#expression-based-population)     | yes        |
| [StructureMap-based population](http://build.fhir.org/ig/HL7/sdc/populate.html#structuremap-based-population) | no         |   

In order to generate a questionnaire response, use the following code example:

```
val questionnaireResponse = ResourceMapper.populate(questionnaire, resource1, resource2, ...)
```

The questionnaire response can then be passed to a `QuestionnaireFragment` to pre-fill the questionnaire (see [Passing questionnaire response](#pass-questionnaire-response)).

# Customize questionnaire

The Structured Data Capture Library takes a standardized approach to the rendering and processing of questionnaires. It uses the FHIR Questionnaire and QuestionnaireResponse resources and follows the SDC IG as closely as possible.

In practice, however, app developers often need to customize the questionnaire beyond what is described in the FHIR standard and the SDC IG. For example, the style of the questionnaire might need to match the rest of the application, or questions might need to be displayed in ways that are not described in the standard (e.g. taking input from conneced devices).

In the rest of the section, we will discuss how to customize the questionnaire for such needs.

## Customize style

The Structured Data Capture Library defines a number of custom attributes to style the questionnaires. For example, `groupHeaderTextAppearance` is used to style the text in any group header. The library also defines a default theme `Theme.Questionnaire` that provides default values for these custom attributes.

The following table details the custom attributes and their default values in `Theme.Questionnaire`:

| Attribute name                        | Default value                                                                                    |
|---------------------------------------|------------------------------------------------------------------------------------------------- |
| `groupHeaderTextAppearance`           | `@style/TextAppearance.MaterialComponents.Headline6`                                             |
| `questionnaireTextInputLayoutStyle`   | `@style/Questionnaire.Widget.MaterialComponents.TextInputLayout.OutlinedBox`                     |
| `questionnaireExposedMenuLayoutStyle` | `@style/Questionnaire.Widget.MaterialComponents.TextInputLayout.OutlinedBox.ExposedDropdownMenu` |
| `chipStyle`                           | `@style/Questionnaire.Widget.MaterialComponents.Chip.Action`                                     |
| `questionnaireTextColor`              | `@color/text_color`                                                                              |

See (see [source code](https://github.com/google/android-fhir/blob/master/datacapture/src/main/res/values/styles.xml))

In order to customize the style of the questionnaire, you need to provide a different theme that provides different values for the custom attributes. The simplest way of doing so is to extend the default theme `Theme.Questionnaire` and provide the the custom attribute values you wish to override. For example, in order to change the text appearance of group headers, define a theme:

```
<style name="Theme.MyQuestionnaire" parent="Theme.Questionnaire">
    <item name="groupHeaderTextAppearance">@style/TextAppearance.MaterialComponents.Subtitle2</item>
</style>
```

To apply the custom theme to your application, set the value of `questionnaire_theme` to your custom theme in the theme of your appliation:

```
<style name="Theme.MyApplication" parent="Theme.MaterialComponents.DayNight">
    ...
    <item name="questionnaire_theme">@style/Theme.MyQuestionnaire</item>
</style>
``` 

## Customize widgets

The Structured Data Capture Gallary uses [widgets](https://github.com/google/android-fhir/tree/master/datacapture/src/main/java/com/google/android/fhir/datacapture/views) to render each question in the questionnaire. There are pre-defined widgets for most [question item types](#questionnaire-item-type) and [question item control types](#questionnaire-item-control) so app developers do not need to do anything special for most questions. However, if the app developer wants to render particular questions in specific ways not described in the FHIR standard or SDC IG, they need to use custom widgets. 

### Create custom widget

In order to create a custom widget, follow the following steps:

1. First, in your application, create a layout file for the custom widget
1. Create a new class that implements `QuestionnaireItemViewHolderFactory`
    1. Pass the layout in the constructor of the factory
    1. Implements the `getQuestionnaireItemViewHolderDelegate` function which should return a `QuestionnaireItemViewHolderDelegate` which implements the following functions:
        - `init`: a delegate function for the `init` function of `RecyclerView.ViewHolder`
        - `bind`: a delegate function for the `bind` function of `RecyclerView.ViewHolder`
        - `displayValidationResult`: displays the validation result for the answer(s) provided by the user
        - `setReadOnly`: configures the UI based on the read-only status of the questionnaire item

See [example](https://github.com/google/android-fhir/blob/master/datacapturegallery/src/main/java/com/google/android/fhir/datacapture/gallery/CustomNumberPickerFactory.kt).

Now that you have defined the custom widget and its behavior, it is time to configure the Structured Data Capture Library in order for the custom widget to be applied to the appropriate questions.

### Apply custom widget to questions

1. Create a `QuestionnaireItemViewHolderFactoryMatcher` that contains:
    - `factory`: this should be the custom widget factory you created earlier
    - `matches`: a predicate that determines if the custom widget should be applied to a `Questionnaire.QuestionnaireItemComponent`
1. Provide a custom implementation of the `QuestionnaireFragment` that overrides `getCustomQuestionnaireItemViewHolderFactoryMatchers`. It should return the a list that contains your `QuestionnaireItemViewHolderFactoryMatcher`.
1. Use your custom implementation of the `QuestionnaireFragment` to render the questionnaire

See [example](https://github.com/google/android-fhir/blob/master/datacapturegallery/src/main/java/com/google/android/fhir/datacapture/gallery/CustomQuestionnaireFragment.kt).

# Localize questionnaire

The library will attempt to find translations in the questionnaire that match Android's system default locale. However, if you intend to use a custom locale for the questionnaire, you can use `Locale.setDefault` method to override the system default.

# The Catalog app

To demonstrates the capabilities of the Structured Data Capture Library, we have created a Catalog app in the `datacapturegallary` module. To run the Catalog app in Android Studio, [create a run/debug configuration](https://developer.android.com/studio/run/rundebugconfig) using the [Android App](https://developer.android.com/studio/run/rundebugconfig#android-application) template and run the app using the configuration.

Alternatively, run the following commands to manually build and install the APK on your device/emulator:

```
$ ./gradlew build :datacapturegallary
$ adb install datacapturegallary/build/outputs/apk/debug/datacapturegallery-debug.apk
```

# Appendix: FHIR specification support

There are two specifications that serve as requirements for the library: 

* [FHIR Questionnaire](https://www.hl7.org/fhir/questionnaire.html)
* [Structured Data Capture Specification](http://build.fhir.org/ig/HL7/sdc/index.html)

In this section, we will provide details on how each requirement in these two specifications is supported by the library.

## FHIR Questionnaire

### Questionnaire item

The following table summarizes the library's support for the key fields in the [questionnaire item element](http://build.fhir.org/questionnaire-definitions.html#Questionnaire.item).

|                   | Support | Notes                           |
|:------------------|:--------|:--------------------------------|
| linkId            | -       |                                 |
| definition        | yes     | See [Definition-based extraction](http://build.fhir.org/ig/HL7/sdc/extraction.html#definition-based-extraction) |
| code              | no      |                                 |
| prefix            | yes     |                                 |
| text              | yes     |                                 |
| type              | yes     | See [Questionnaire item type](#questionnaire-item-type)  |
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
| item              | no      | WIP                             |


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

### Questionnaire item control

Amongst SDC [advanced rendering extensions](http://build.fhir.org/ig/HL7/sdc/rendering.html), we provide support for [`itemControl`](https://build.fhir.org/codesystem-questionnaire-item-control.html) which allows for the selection of a specific control widget for questionnaire items. See [example usage](http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl). Please note that item controls are only compatible with certain questionnaire item types (e.g. drop down item control cannot be applied to boolean type questions). This is listed in the `Compatible item type` column in the following table. Unsupported item controls are omitted in the table below.

|Item control   | Compatible item type | Notes                                         |
|:--------------|:---------------------|:----------------------------------------------|
| Page          | Group                |                                               |
| Auto-complete	| Choice               | Filter-forward based on inlined answerOptions |
| Drop down	| Choice               | Default for 4 or more answer options          |
| Check-box	| Choice               | Default for repeat answers                    |
| Radio Button	| Choice               | Default for less than 4 answer options        |
| Slider        | Integer              | WIP                                           |

### Value constraint

The library supports the following [value constraints](http://build.fhir.org/ig/HL7/sdc/behavior.html#value-constraints) which limit the allowed values for answers.

|Value constraint    | Support | Notes                              |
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


### Choice Restriction

The library supports the following [choice restrictions](http://build.fhir.org/ig/HL7/sdc/behavior.html#choice-restriction). Note some of these are already covered in [Questionnaire item support](#questionnaire-item-support).

|Choice restriction    | Support | Notes                           |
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


### Other extensions
* Hidden / Yes
* choice orientation (for itemLayout) / WIP
* entryFormat / No
* optionPrefix / No

# Other relevant features

| Feature/Extensions     | Notes                                             |
|:-----------------------|:--------------------------------------------------|
| Prefill questionnaire  | Provide an optional questionnaire response to the library in order to pre-fill the questionnaire in the UI. This is normally used together with questionnaire population.                     
| Language extension support	| Provide translations for questionnaires      
| Custom widgets	       | Implement custom widgets for specific questionnaire items (e.g. bar code widget) that are not supported by the library, or to override the default widget provided by the library           
| Validator API (WIP)	   | Validate a QuestionnaireResponse conforms to the Questionnaire it is linked to                                            
