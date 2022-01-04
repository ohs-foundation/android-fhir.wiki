This document is _work-in-progress_.

# Overview

The _FHIR Engine Library_ is a Kotlin library that makes it easy to manage FHIR resources on Android and synchronize them with FHIR servers.

Today, there are a growing number of tools and software libraries supporting the use of [FHIR](https://www.hl7.org/fhir/) on various platforms. However, developer support for FHIR on Android is still lacking. Typically, Android healthcare applications still use proprietary data models, and as a result, suffer from a lack of interoperability. The FHIR Engine Library addresses this problem by provding a set of APIs to help manage FHIR resources on Android, allowing easier integration with other software systems using FHIR. 

<p align="center">
[[fhir-engine-components.png|width=640px]]
</p>

<p align="center">
Figure 1: Fhir Engine Library components
</p>

The backbone of the FHIR Engine Library is the SQLite database storing FHIR resources in serialized JSON format. Built on top of the database, there are three major API components in the FHIR Engine Libary:

- **Data Access API**: basic access to local FHIR resources, namely, the CRUD operations: create, read, update, and delete
- **Search API**: a Kotlin DSL (domain-specific language) for searching local FHIR resources
- **Sync API**: synchronizes local FHIR resources with FHIR backends

This is the main library for building a mobile based clinical data repository
using FHIR. It provides:

- SQLite database for FHIR resources
- APIs for accessing (create, read, update, and delete) FHIR resources in the
  database
- APIs for searching FHIR resources in the database
- Sync API for synchronization of resources with a FHIR server

# Getting started

To get started, you need an Android Studio project first. If you are new to Android, start with the [Build Your First App](https://developer.android.com/training/basics/firstapp) tutorial. The rest of this document assumes familiarity with the fundamentals of Android development.

TODO: Add Android Studio and Android API level requirements.

## Add the FHIR Engine Library

Once you have set up your project in Android Studio, you can add the FHIR Engine Library to your app by adding the following dependency in your app's `build.gradle` file. 

```
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-alpha05")
}
```

## Set up package options

Next, add the following block to the app-level build script:

```
android {
  packagingOptions {
    pickFirst("META-INF/ASL-2.0.txt")
    pickFirst("META-INF/LGPL-3.0.txt")
  }
}
```

Once this is done and you have synchronized your Gradle project, you are ready to create a FHIR Engine object.

## Create a FHIR Engine

To create a fhir engine instance as a property:

```
val fhirEngine: FhirEngine by lazy { FhirEngineBuilder(this).build() }
```

# Manage FHIR resources locally

## Use HAPI FHIR Structures

https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-structures-r4/

https://hapifhir.io/hapi-fhir/docs/model/working_with_resources.html

To create a patient

```
val patient = Patient().apply{
  id = "19682646"
  gender = Enumerations.AdministrativeGender.MALE
  name = HumanName().apply {
    addGiven("Lance")
    addGiven("Thomas")
    family = "East"
  }
}
```

## Create FHIR resources

To save a patient using coroutine:

## Read FHIR resources

viewModelScope.launch {
  fhirEngine.save(resource)
}

## Update FHIR resources

To update an existing patient:

```
viewModelScope.launch {
  fhirEngine.update(patient)
}
```

## Delete FHIR resources

```
viewModelScope.launch {
  fhirEngine.load(Patient::class.java, "19682646")
  fhirEngine.remove(Patient::class.java, "19682646")
}
```

# Search FHIR resources

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries. The SDK supports all search parameters specified in https://www.hl7.org/fhir/searchparameter-registry.html.

The following are common examples for using the search API

***Example 1: Searching for patients from the city of Nairobi (Kotlin)***
```
     val patients: List<Patient> = fhirEngine.search()
        .of(Patient::class.java)
        .filter(string(Patient.ADDRESS_CITY, ParamPrefixEnum.EQUAL, value: "NAIROBI"))
        .run()
```

***Example 2: Search for a resource by search parameters:***
```
val patients = fhirEngine
  .search<Patient> {
    filter(Patient.NAME) {
      modifier = StringFilterModifier.CONTAINS
      value = "Lance"
    }
    sort(Patient.FAMILY, Order.ASCENDING)
    count = 100
    from = 0
  }
```
In the above example, the query will return up to 100 patients whose name contains the string "Lance" (case insensitive) and the list will be ordered by family name in ascending order.

***Example 3: TBD:***

*[Todo: explain how to search by different data types? string, number etc and the search modifiers? Add additional examples for common search use cases]*

# Sync data with FHIR server

There are two ways to synchronize with a FHIR server, you can use one-time sync to trigger a sync job on user demand, or schedule a periodic sync job that will synchronize automatically with the FHIR server.

In both cases, you need to provide an implementation of FhirSyncWorker :

```
class FhirPeriodicSyncWorker(context: Context) : FhirSyncWorker(context) {
  override fun getFhirEngine() = ...
  override fun getDataSource() = ...
  override fun getSyncData() = ...
}
```
in which getFhirEngine() returns the fhir engine instance you created earlier, getDataSource() implements the DataSource interface that specifies how the server returns data. 

For detailed implementation see https://github.com/google/android-fhir/blob/master/reference/src/main/java/com/google/android/fhir/reference/data/FhirPeriodicSyncWorker.kt

# Privacy & Security 

## Database encryption

In FHIREngine, by default, we utilize Android [encryption](https://source.android.com/security/encryption) and support Android 5.0 and above. This ensures data is always encrypted at rest.

On Android 6.0 or above, FHIREngine offers **additional** application level database encryption via SQLChiper. 

To enable database encryption, you should invoke the `FhirEngineProvider#init(FhirEngineConfiguration)` in your `Application#onCreate` before creating any instance of `FhirEngine`. You can select one of the two database error handlings:

* `UNSPECIFIED`: All database errors will be propagated to the call site. The caller shall handle the database error on a case-by-case basis.
* `RECREATE_AT_OPEN`: If a database error occurs at open, automatically recreate the database. This strategy is **NOT** respected when opening a previously unencrypted database with an encrypted configuration or vice versa. An `IllegalStateException` is thrown instead.

Here is a code snippet of enabling database encryption with `RECREATE_AT_OPEN` error handling strategy:

```
FhirEngineProvider.init(
  FhirEngineConfiguration(
    enableEncryptionIfSupported = true, 
    databaseErrorStrategy = RECREATE_AT_OPEN
  )
)
```

# Demo app

To demonstrate the capabilities of the FHIR Engine Library, we have created the *FHIR Engine Demo* app.

To run this app in Android Studio, [create a run/debug configuration](https://developer.android.com/studio/run/rundebugconfig) for the `demo` module using the [Android App](https://developer.android.com/studio/run/rundebugconfig#android-application) template and run the app using the configuration.

Alternatively, run the following command to build and install the debug APK on your device/emulator:

```
$ ./gradlew :demo:installDebug
```
