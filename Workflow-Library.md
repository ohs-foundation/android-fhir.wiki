# Overview

The `Workflow` Library uses digital guidelines to provide decision support and analytics in clinical workflows.

| Operation                  | Status         | Notes                                                                |
| -------------------------- | -------------- | -------------------------------------------------------------------- |
| Measure/$evaluate-measure  | Alpha          | See https://www.hl7.org/fhir/measure-operation-evaluate-measure.html |
| PlanDefinition/$apply      | In development | See https://www.hl7.org/fhir/plandefinition-operation-apply.html     |

Future features of the library will provide support for Tasking and other Workflow related requirements

# Getting started

To get started, you need an Android Studio project first. If you are new to Android, start with the [Build Your First App](https://developer.android.com/training/basics/firstapp) tutorial. The rest of this document assumes familiarity with the fundamentals of Android development.

The SDK supports Android 21 (lollipop) and above. Android Studio 4.0 or above is required for [Java 8 library desugaring](https://developer.android.com/studio/preview/features#j8-desugar).

## Add the Workflow Library

Once you have set up your project in Android Studio, you can add the Workflow Library to your app by adding the following dependency in your app's `build.gradle` file. 

```
dependencies {
  implementation("com.google.android.fhir:workflow:0.1.0-alpha01")
}
```

Once this is done and you have synchronized your Gradle project, proceed to the next section to start using the library's APIs.

## Obtain a reference to the FhirOperator:
```
private val fhirOperator = FhirOperator(
fhirContext = FhirContext.forCached(FhirVersionEnum.R4),
 fhirEngine = FhirEngineProvider.getInstance(ApplicationProvider.getApplicationContext())
)
```

## Use FhirOperator APIs

**1. Evaluate Individual Subject Matters:**
```
fhirOperator.evaluateMeasure(
 url = "http://fhir.org/guides/who/anc-cds/Measure/ANCIND01",
 start = "2020-01-01",
 end = "2020-01-31",
 reportType = "subject",
 subject = "charity-otala-1",
 practitioner = "jane",
 lastReceivedOn = null
)
```

**2. Evaluate Population Matters:**
```
val measureReport : MeasureReport =
 fhirOperator.evaluateMeasure(
   url = "http://fhir.org/guides/who/anc-cds/Measure/ANCIND01",
   start = "2019-01-01",
   end = "2021-12-31",
   reportType = "population",
   subject = null,
   practitioner = "jane",
   lastReceivedOn = null
 )
```
**3. Generate Care Plan for a Patient:**

```
val plan: CarePlan = fhirOperator.generateCarePlan(
 planDefinitionId = "plandefinition-RuleFilters-1.0.0",
 patientId = "Reportable",
 encounterId = "reportable-encounter"
)
```

See [FhirOperatorTest.kt](https://github.com/google/android-fhir/blob/master/workflow/src/test/java/com/google/android/fhir/workflow/FhirOperatorTest.kt) for more details on how to set up data.

# Data safety
This library does not collect or share any personal or sensitive [user data](https://developer.android.com/guide/topics/data/collect-share) with any third party libraries or SDKs.


