### **This documentation is under construction**

***
# Outline
1. [About the FHIR Engine Library](#about-the-fhir-engine-library)
2. [Using the FHIR Engine Library in your project](#using-the-fhir-engine-library-in-your-project)
3. [Data Storage and Data Access APIs](#data-storage-on-device-database-and-data-access-apis)
4. [Search API](#search-api)
5. [Sync API](#sync-api)


## About the FHIR Engine Library

This is the main library for building a mobile based clinical data repository using FHIR. To use the FHIR Engine Library, first add it to your project. You will then have access to the set of supported APIs. Select from any to see common usage examples.

* SQLite database for FHIR resources
* Set of Data-Access APIs (create, read, update, and delete) for accessing FHIR resources in the database - [view examples](#data-storage-on-device-database-and-data-access-apis)
* Search APIs searching FHIR resources in the database - [view examples](#search-api)
* [Sync API](#sync-api) for synchronization of resources with a FHIR server

## Add FHIR Engine to your project

To use the FHIR engine library, add the following dependency to your build script. Note: this is based on the latest version at time of writing. See [releases here](https://github.com/google/android-fhir/releases)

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

## Data Storage (on device database) and Data Access APIs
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

## Search API

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries. The SDK supports all search parameters specified in https://www.hl7.org/fhir/searchparameter-registry.html.

Ex 1: Searching for patients from the city of Nairobi (Kotlin)

```
val patients: List<Patient> = fhirEngine.search()
    .of(Patient::class.java)
    .filter(string(Patient.ADDRESS_CITY, ParamPrefixEnum.EQUAL, value: "NAIROBI"))
    .run()
```

Ex 2: Search for a resource by search parameters:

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

[Todo: explain how to search by different data types? string, number etc and the search modifiers? Add additional examples for common search use cases]

## Sync API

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