# Search FHIR resources

You can search for resources in a FHIR Engine instance using the Android FHIR SDK's Search DSL or [FHIR search strings](https://www.hl7.org/fhir/search.html). The SDK supports [all defined search parameters](https://www.hl7.org/fhir/searchparameter-registry.html).

See the full list of [FHIR search specification support](https://github.com/google/android-fhir/wiki/FHIR-search-specification-support).

## Search using the Search DSL

The following are common examples for using the search API

### Simple search

Searching for patients from the city of Nairobi

```kotlin
val patients: List<Patient> = fhirEngine.search()
  .of(Patient::class.java)
  .filter(string(Patient.ADDRESS_CITY, ParamPrefixEnum.EQUAL, value: "NAIROBI"))
  .run()
```

### Search with AND Operator

This example shows how to search for a Patient with the full name of "Rocky Balboa" using the AND operator to join the Patient.Given name and Patient.Family name

```kotlin
fhirEngine.search<Patient> {
 filter(Patient.GIVEN, {
   value = "Rocky"
   modifier = StringFilterModifier.MATCHES_EXACTLY
 })

 filter(Patient.FAMILY, {
   value = "Balboa"
   modifier = StringFilterModifier.MATCHES_EXACTLY
 })

 operation = Operation.AND
}
```

### Complex search queries

In this search, we are returning all Patients who have completed their Influenza vaccination in India uses different coded concepts.

```kotlin
fhirEngine.search<Patient> {
   has<Immunization>(Immunization.PATIENT) {
     filter(
       Immunization.VACCINE_CODE, {
         value = of(Coding("http://hl7.org/fhir/sid/cvx", "140", "Influenza, seasonal, injectable, preservative free"))
       }
     )

     // Follow Immunization.ImmunizationStatus
     filter(Immunization.STATUS, {
         value = of(Coding("http://hl7.org/fhir/event-status", "completed", ""))
       }
     )
   }
 
   filter(
     Patient.ADDRESS_COUNTRY, {
       modifier = StringFilterModifier.MATCHES_EXACTLY
       value = "IN"
     }
   )
 }
```

### Search for a resource by search parameters

In this example, the query will return up to 100 patients whose name contains the string "Lance" (case insensitive) and the list will be ordered by family name in ascending order.

```kotlin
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

### Search Patient compartment for Encounters and Observations

Get me all the Encounters and Observations for a given patient with id : 77ec878f-7626-4574-8fa6-a46ac315b1af
```kotlin
GlobalScope.launch {
 val observations =
   fhirEngine.search<Observation> {
     filter(Observation.SUBJECT, { value = "Patient/77ec878f-7626-4574-8fa6-a46ac315b1af" })
   }

 val conditions =
   fhirEngine.search<Condition> {
     filter(Condition.SUBJECT, { value = "Patient/77ec878f-7626-4574-8fa6-a46ac315b1af" })
   }
}
```

### Find all Patients with Observation by Code

Find me all Patients with Observation for Fever using codes: **SNOMED-CT: 386661006** OR **LOINC: 45701-0**

```kotlin
GlobalScope.launch {
 val patients =
   fhirEngine.search<Patient> {
     // All patients who are subjects in the Observations matching the filter criteria
     has<Observation>(Observation.SUBJECT) {
       filter(
         Observation.CODE,
         {
           of(Coding("http://snomed.info/sct", "386661006", "Fever" ))
         }, {
           of(Coding("http://loinc.org", "45701-0", "Fever"))
         }, operation = Operation.OR
       )
     }
   }
}
```

## Search using FHIR search strings

You can also search resources in a FHIR Engine instance using [FHIR search strings](https://www.hl7.org/fhir/search.html).

Complex queries including FHIRPath expressions, global common search parameters, modifiers, prefixes, chained parameters are not supported.

```kotlin
val result = fhirEngine.search("Patient?active=true&gender=male&_sort=-name,gender&_count=11")
```

