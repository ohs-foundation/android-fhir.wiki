
## Things to know before starting

* **Generation of UUIDs:** As of the beta release, when creating new FHIR Resources, if you do not specify an id for the Resource, the FHIREngine will generate a UUID and return this

* **Use of http PUT/PATCH for Sync:** The sync operation is designed to use http PUT for creation of Resources and http PATCH for updates

* **Configure FHIR Server:** Please ensure that the FHIR server is configured to support PUT - see [https://www.hl7.org/fhir/http.html#upsert](https://www.hl7.org/fhir/http.html#upsert)

## Getting started

To get started, you need an Android Studio project first. If you are new to Android, start with the [Build Your First App](https://developer.android.com/training/basics/firstapp) tutorial. The rest of this document assumes familiarity with the fundamentals of Android development.

The SDK supports Android 21 (lollipop) and above. Android Studio 4.0 or above is required for [Java 8 library desugaring](https://developer.android.com/studio/preview/features#j8-desugar).
## Add the FHIR Engine Library

Once you have set up your project in Android Studio, you can add the FHIR Engine Library to your app by adding the following dependency in your app's `build.gradle` file.

```kotlin
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-beta02")
}
```

### Set up package options

Next, add the following block to the app-level build script:

```kotlin
android {
  packagingOptions {
    pickFirst("META-INF/ASL-2.0.txt")
    pickFirst("META-INF/LGPL-3.0.txt")
  }
}
```

Once this is done and you have synchronized your Gradle project, you are ready to create a FHIR Engine object.

### Create a FHIR Engine

To obtain a reference to the FhirEngine we suggest to do the initialization of the Engine once in the Application class’s onCreate()

```kotlin
FhirEngineProvider.init(
 FhirEngineConfiguration(
   enableEncryptionIfSupported = true,
   DatabaseErrorStrategy.RECREATE_AT_OPEN
 )
)

val fhirEngine = FhirEngineProvider.getInstance(this)
```

See  [FhirApplication.kt](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/FhirApplication.kt) in the demo app for more details.