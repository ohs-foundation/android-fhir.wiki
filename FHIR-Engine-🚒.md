### On this page

1. [Introduction](#introduction)
1. [Using the FHIREngine Library](#using-the-fhirengine-library)
1. [Database Encryption](#database-encryption)
1. [FHIREngine APIs](#fhirengine-apis)
1. [Best Practices] - Under construction

### Introduction

The FHIREngine Library is the main library for leveraging FHIR as a clinical data repository and building offline capable mobile first applications against the FHIR specification (e.g. for search). The goal is to greatly accelerate the adoption of FHIR by mobile application developers.

### Using the FHIREngine Library
To use the FHIR Engine Library in your project add the following dependency to your build script. 
_Note: this is based on the latest version at time of writing. See [releases here](https://github.com/google/android-fhir/releases)_

```
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-alpha03")
}
```

Next, add the following block to the app-level build script:

```
android {
  packagingOptions {
    pickFirst("META-INF/ASL-2.0.txt")
    pickFirst("META-INF/LGPL-3.0.txt")
  }
}
```

to create a fhir engine instance as a property:

```
val fhirEngine: FhirEngine by lazy { FhirEngineBuilder(this).build() }
```

You will then have access to the set of [supported APIs](#fhirengine-apis).

### Database encryption
In FHIREngine, by default, we store FHIR resources in a SQLite database which is unencrypted unless it is stored on a device that supports [Full-Disk Encryption](https://source.android.com/security/encryption/full-disk) or [File-Based Encryption](https://source.android.com/security/encryption/file-based). On Android 6.0 or above, FHIREngine offers an application level database encryption via SQLChiper. To enable database encryption, you should invoke the `FhirEngineProvider#init(FhirEngineConfiguration)` in your `Application#onCreate` before creating any instance of `FhirEngine`. You can select one of the two database error handlings:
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

### FHIREngine APIs
- [Data Storage and Data Access APIs](#local-data-storage-and-data-access-apis)
- [Search API](#search-api)
- [Sync API](#sync-api)

#### Local data storage and Data Access APIs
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

#### Search API

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries. The SDK supports all search parameters specified in https://www.hl7.org/fhir/searchparameter-registry.html.

##### Using the Search API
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

#### Sync API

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