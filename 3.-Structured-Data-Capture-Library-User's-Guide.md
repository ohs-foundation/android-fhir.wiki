## This documentation is under construction

## API
* [Android FHIR SDK Data Capture API](https://github.com/google/android-fhir/wiki/Android-FHIR-SDK-Data-Capture-API)

# Outline

1. [Using the data-capture library in your project](#add-the-data-capture-dependency-to-your-project) 
2. [Adding a Questionnaire Fragment](#add-a-questionnairefragment)
3. [Localization (internationalisation)](#localization)
4. [Customization](#customization)
5. [Common problems](#common-problems)
6. [Defining custom widgets](#defining-custom-widgets)
6. [Using the SDC API](Using-the-Structured-Data-Capture-API) 

## Add the data-capture dependency to your project

### Google Maven

To use the SDC library, add the following to your `build.gradle` script. Note: this is based on the latest version at time of writing. See [releases here](https://github.com/google/android-fhir/releases)

```
dependencies {
    implementation 'com.google.android.fhir:data-capture:0.1.0-alpha04'
}
```

### Using a local build of the library

Assuming that the Project directory structure is Project/libs Project/app

1. Clone the android-fhir repository
2. Make the Project
3. Locate the aar eg: You will find the core.aar in android-fhir\core\build\outputs 
4. Copy the aar to the Project/libs directory 

5. edit build.gradle of the Project

```
allprojects {
    repositories {
        google()
        jcenter()
        flatDir {
            dirs '../libs'
        }
        
    }
}
```
And then you can import the library in your app / module by adding it as a dependency in the build.gradle (app)
    implementation(name:'aar_name', ext:'aar')

### Using snapshots

If you want to use an unreleased version of android-fhir, you can do so by downloading the maven repository that is created in each build.

To acquire the maven repository, go the the [actions](https://github.com/google/android-fhir/actions) page, and click on the build you want.
In the build `artifacts` dropdown, you will find a `maven-repository.zip` file.
After downloading and extracting it to a local folder, you can add it to your gradle setup via:

```
repositories {
  maven {
    url "file:///<path to the unzipped folder>"
  }
}
```

These artifacts are versioned as a combination of the current version + buildid (e.g. `0.1.0-alpha01-build_123`). You can find the version in the zip file by checking the contents of it and update your build file to match that version.

## Add a `QuestionnaireFragment`

The following code snippet renders a questionnaire using a FHIR questionnaire resource and an optional questionnaire response resource.

```
if (savedInstanceState == null) {
    val fragment = QuestionnaireFragment()
    fragment.arguments = bundleOf(
        QuestionnaireFragment.BUNDLE_KEY_QUESTIONNAIRE to questionnaireJsonString
        QuestionnaireFragment.BUNDLE_KEY_QUESTIONNAIRE_RESPONSE to
            questionnaireResponseJsonString
    )

    supportFragmentManager.commit {
        add(R.id.container, fragment, QUESTIONNAIRE_FRAGMENT_TAG)
    }
}
```

## Localization
The library will attempt to find translations in the questionnaire that match Android's system default locale. However, if you intend to use a custom locale for the questionnaire, you can use `Locale.setDefault` method to override the system default.

## Customization
1. Dimensions defined in values/dimens.xml belonging to the SDC library can be overridden by defining `<dimen tools:override="true" name="item_name_in_SDC">"any_value"</dimen>` in the application values/dimens.xml file.

## Common build problems
1. Build failed java heap space

   Set `org.gradle.jvmargs=-Xmx2048m` in project gradle.properties . If it still fails you can further increase the memory.

2.  More than one file was found with OS independent path 'mozilla/public-suffix-list.txt'.

    Add this line to the packagingOptions in the build.gradle of you app

    `packagingOptions {
            exclude 'mozilla/public-suffix-list.txt'
        }`

## Defining custom widgets
in order to use custom widgets for questionnaires, you can provide your own implementation of `QuestionnaireItemViewHolderFactory` by overriding `getCustomQuestionnaireItemViewHolderFactoryMatchers`. 

[Todo: add code snippet]

* First, create a layout file and use a `QuestionnaireItemViewHolderFactory` that references the layout file. This is where the behavior of the widget is implemented. [See code sample](https://github.com/google/android-fhir/blob/master/datacapturegallery/src/main/java/com/google/android/fhir/datacapture/gallery/CustomNumberPickerFactory.kt)
* Secondly, create a `QuestionnaireItemViewHolderFactoryMatcher` that matches a questionnaire item to the custom widget. This logic will be called to determine if the custom widget should be used during the rendering of a questionnaire. 
* Finally, override `getCustomQuestionnaireItemViewHolderFactoryMatchers` and add your fragment to the UI as above.