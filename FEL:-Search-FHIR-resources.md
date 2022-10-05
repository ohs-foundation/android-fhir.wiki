# Search FHIR resources

Provides support for the FHIR search specification. Uses the Kotlin DSL syntax for constructing queries. The SDK supports all search parameters specified in https://www.hl7.org/fhir/searchparameter-registry.html.

For a list of the FHIR API support see here

## Search examples using FHIR Engine

The following are common examples for using the search API

### Simple search

Searching for patients from the city of Nairobi

```
val patients: List<Patient> = fhirEngine.search()
  .of(Patient::class.java)
  .filter(string(Patient.ADDRESS_CITY, ParamPrefixEnum.EQUAL, value: "NAIROBI"))
  .run()
```

### Search with AND Operator

This example shows how to search for a Patient with the full name of "Rocky Balboa" using the AND operator to join the Patient.Given name and Patient.Family name

```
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

```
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

### Search Patient compartment for Encounters and Observations

Get me all the Encounters and Observations for a given patient with id : 77ec878f-7626-4574-8fa6-a46ac315b1af
```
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

### Find all Patients with Observation using Code

Find me all Patients with Observation for Fever using codes: **SNOMED-CT: 386661006** OR **LOINC: 45701-0**

```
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
