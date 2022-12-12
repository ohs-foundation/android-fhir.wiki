The $Apply operator applies a given PlanDefinition to a patient. The operator will run through the actions defined in the plan, determine applicability by evaluating the applicability conditions defined for the action and convert the applicable actions into the resulting CarePlan activities. 

With a Plan Definition and a Patient 

```kotlin
val planDefinitionStr =
 """
   {
     "resourceType": "PlanDefinition",
     "id": "Test-PlanDefinition"
     ...
   }
 """.trimIndent()

val patientStr =
 """
 {
   "resourceType": "Patient",
   "id": "Test-Patient"
   ...
 }
 """
```

Add the objects to the Engine: 
```kotlin
val jsonParser = MyApplication.fhirContext(this).newJsonParser()

MyApplication.fhirEngine(this).apply {
 create(jsonParser.parseResource(planDefinitionStr) as PlanDefinition)
 create(jsonParser.parseResource(patientStr) as Patient)
}
```
And call FhirOperator.generateCarePlan with the ID of the PlanDefinition and the patient ID desired. An optional Encounter ID can also be provided.  
```kotlin
val carePlan = MyApplication.fhirOperator(this).generateCarePlan(
 planDefinitionId = "Test-PlanDefinition",
 patientId = "Test-Patient"
)
```


