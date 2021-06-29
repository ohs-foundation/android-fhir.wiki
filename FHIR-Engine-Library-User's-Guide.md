### **This documentation is under construction**

***

# Using the FHIR Engine Library

This is the main library for building a mobile based clinical data repository using FHIR. To use the FHIR Engine Library, first add it to your project. You will then have access to the set of supported APIs. Select from any to see common usage examples.

* SQLite database for FHIR resources
* Set of Data-Access APIs (create, read, update, and delete) for accessing FHIR resources in the database - [view examples](#data-storage-on-device-database-and-data-access-apis)
* Search APIs searching FHIR resources in the database - [view examples](#search-api)
* Sync API for synchronization of resources with a FHIR server

## Add FHIR Engine to your project

To use the FHIR engine library, add the following dependency to your build script:

```
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-alpha02")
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

## Data Storage (on device database) and Data Access APIs
We have implemented a SQLite database on Android for FHIR resources. Access to the data is via the Data Access APIs

**Storing a patient** (in Kotlin)
```
fhirEngine.save(patient)
fhirEngine.saveAll(patient1, patient2)
```

**Database operations** (in Kotlin)

The data access APIs provides CRUD capabilities.
```
val patient = fhirEngine.load(Patient::class.java, id: "first-patient")

patient.gender = Enumeration.AdministrativeGender.MALE
fhirEngine.update(patient)

fhirEngine.remove(Patient::class.java, id: "first-patient")
```

## Search API

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries

Example: Searching for patients from the city of Nairobi (Kotlin)

```
val patients: List<Patient> = fhirEngine.search()
    .of(Patient::class.java)
    .filter(string(Patient.ADDRESS_CITY, ParamPrefixEnum.EQUAL, value: "NAIROBI"))
    .run()
```

## Sync API