# Introduction

The _FHIR Engine Library_ is an Android Kotlin library that makes it easy to persist and manage FHIR resources on Android, as well as synchronizing such resources with FHIR servers.

Today, there are a growing number of tools and utilities supporting the use of [FHIR](https://www.hl7.org/fhir/) on a number of different platforms. However, there is still a lack of infrastructure to support native FHIR development on Android. This has resulted in healthcare applications on Android to have adopted proprietary data model, damaging interoperability. The FHIR Engine Library aims to improve the developer experience to write healthcare applications on Android by provding a set of APIs to store FHIR resources on Android and communicate with a FHIR backend. 

[[fhir-engine-components.png|width=600px]]

*Figure 1: Fhir Engine Library components*

The FHIR Engine Library has a resource database. There are three major APIs in the FHIR Engine Libary.

- Data Access API
- Search API
- Sync API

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

Once this is done and you have synchronized your Gradle project, the next step is to create some FHIR resources.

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

## Create a FHIR Engine

to create a fhir engine instance as a property:

```
val fhirEngine: FhirEngine by lazy { FhirEngineBuilder(this).build() }
```

You will then have access to the set of [supported APIs](#fhirengine-apis).

## Create patient

## Save patient

## Sync patient

# Using FHIR Engine

## Local data storage and Data Access APIs
We have implemented a SQLite database on Android for FHIR resources. Access to the data is via the Data Access APIs

**Creating and saving a patient** (in Kotlin)

To create a patient (we use hapi structures lib)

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

To save a patient using coroutine:

viewModelScope.launch {
  fhirEngine.save(resource)
}

**Updating a patient**

To update an existing patient:

```
viewModelScope.launch {
  fhirEngine.update(patient)
}
```

**Loading or removing a resource**

To load or remove a resource, you only need to specify the type and the id

```
viewModelScope.launch {
  fhirEngine.load(Patient::class.java, "19682646")
  fhirEngine.remove(Patient::class.java, "19682646")
}
```

## How to search

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries. The SDK supports all search parameters specified in https://www.hl7.org/fhir/searchparameter-registry.html.

### Using the Search API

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

#### How to sync data with the server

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

# Work with a FHIR server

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