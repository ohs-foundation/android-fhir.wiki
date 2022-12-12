# Overview

The [Workflow](https://build.fhir.org/workflow.html) Library provides decision support logic and analytics in clinical workflows. Authors of digital guidelines develop reports ([Measure](https://build.fhir.org/measure.html)) and individualized clinical procedures ([PlanDefinition](https://build.fhir.org/plandefinition.html)) to be run on FHIR Databases. Both assets rely on [FHIR Libraries](https://build.fhir.org/library.html) that can be written in [Clinical Quality Language](https://cql.hl7.org/) or [FhirPath](https://hl7.org/fhir/fhirpath.html). To execute such workflows, this library implements the two major FHIR operations, Measure [$Evaluate](https://build.fhir.org/operation-measure-evaluate-measure.html) and Plan Definition [$Apply](https://build.fhir.org/plandefinition-operation-apply.html), as well as the lower-level Library [$Evaluate](https://build.fhir.org/ig/HL7/cqf-recommendations/OperationDefinition-cpg-library-evaluate.html) operation:    

1. The [Measure](https://build.fhir.org/measure.html) resource is a reporting-definition tool that supports the evaluation of clinical measures, such as the percentage of patients who received a recommended screening or the number of patients with a specific condition who received appropriate treatment. The output of this operation will be a Report resource, which includes the results of the evaluation. The Report resource will include details about the individual measures that were evaluated, the scores for those measures, and any relevant supporting information. It may also include references to other resources that are relevant to the evaluation, such as observations or procedures that were used to calculate the measure scores. These calculations can be used to assess the performance of a healthcare provider or organization and can help identify areas for improvement. 

1. The [PlanDefinition](https://build.fhir.org/plandefinition.html) resource describes a plan or protocol for the care of a given patient. This could include a treatment plan for a specific condition, a discharge plan for a hospitalized patient, or a care plan for managing chronic illness. The output of this operation will be a CarePlan resource, which represents the plan that has been tailored and applied to the specific patient or group of patients. The CarePlan resource will include details about the actions that are part of the plan, the timing and frequency of those actions, and any relevant supporting information. It may also include references to other resources that are relevant to the plan, such as observations or procedures that are part of the plan. The Apply operator can be used to determine the specific actions or interventions that should be taken as part of a care plan, based on the patient's current status and other relevant factors. For example, it could be used to determine which medications a patient should be prescribed or to identify any necessary referrals to other healthcare providers.

1. The [Library](https://build.fhir.org/library.html) resource describes a container for clinical knowledge assets. One of these assets is a shareable library of clinical logic, written in Clinical Quality Language (CQL). Users of the Workflow library can call an evaluation operator directly from the Library resource and run individual expressions at will. The output will be Parameters resource with the results of each expression evaluated. This operator should be used when the use case does not fit into a PlanDefinition or a Measure Evaluate.  

It's recommended that these 3 types of resources are authored within the scope of a [FHIR IG](https://www.hl7.org/fhir/implementationguide.html). The IG can then be published online and imported by the Android SDK. To import an IG, Android SDK users must simply copy the required files from the IG package into the `assets` folder and parse those files using the regular FHIR Parser.  

The workflow library is dependent on the [Engine library](https://github.com/google/android-fhir/wiki/FHIR-Engine-Library). Operations execute over the dataset saved in the FhirEngine instance. 

Future features of the library will provide support for Tasking and other Workflow related requirements

# Getting started

To get started, you need an Android Studio project first. If you are new to Android, start with the [Build Your First App](https://developer.android.com/training/basics/firstapp) tutorial. The rest of this document assumes familiarity with the fundamentals of Android development.

The SDK supports Android 26 (Oreo) and above. Android Studio 4.0 or above is required for [Java 8 library desugaring](https://developer.android.com/studio/preview/features#j8-desugar).

This guide is intended for developers who are familiar with basic Android development with Kotlin, and proficient in working with FHIR concepts and resources.

## Add the Workflow Library

Once you have set up your project in Android Studio, set the `minSdk` of the app to `26` and add the Engine and Workflow modules to your app's build.gradle file: 

```gradle
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-beta02")
  implementation("com.google.android.fhir:workflow:0.1.0-alpha02")
}
```

Add the following Packaging Options to avoid compilation errors: 

```gradle
android {
  //...
  packagingOptions {
    pickFirst('META-INF/ASL-2.0.txt')
    pickFirst('META-INF/LGPL-3.0.txt')
    pickFirst('META-INF/LICENSE.md')
    pickFirst('META-INF/NOTICE.md')
    pickFirst('META-INF/sun-jaxb.episode')
  }
}
```
Once this is done and you have synchronized your Gradle project, proceed to the next section to start using the library's APIs.

## Initialize and get a FhirOperator

All workflow requests are made through a `FhirOperator` instance, which should be initialized in the `Application.onCreate` function, together with the Engine's initialization. The `FhirOperator` is your main access point to all clinical decision support implementations in the SDK. 

The snippet below demonstrates how to pre-load a single operator to your application. Notice how the Workflow module requires a choice of FhirVersion, `R4` in this case. 

```kotlin
class MyApplication : Application() {
 private val inSync = LazyThreadSafetyMode.SYNCHRONIZED
 
 // Only initiate when used for the first time, not when the app is created.
 private val fhirEngine: FhirEngine by lazy(inSync) { FhirEngineProvider.getInstance(this) }
 private val fhirContext: FhirContext by lazy(inSync) { FhirContext.forCached(FhirVersionEnum.R4) }
 private val fhirOperator: FhirOperator by lazy(inSync) { FhirOperator(fhirContext, fhirEngine) }
 
 override fun onCreate() {
   super.onCreate()
 
   FhirEngineProvider.init(
     FhirEngineConfiguration(
       enableEncryptionIfSupported = true,
       DatabaseErrorStrategy.RECREATE_AT_OPEN
     )
   )
 
   thread {
     fhirOperator //Initializes the object in the background. 
   }
 }
 
 companion object {
   fun fhirEngine(context: Context) = (context.applicationContext as MyApplication).fhirEngine
   fun fhirContext(context: Context) = (context.applicationContext as MyApplication).fhirContext
   fun fhirOperator(context: Context) = (context.applicationContext as MyApplication).fhirOperator
 }
}
```
 
Don't forget to add the custom MyApplication to the AndroidManifest.xml

```xml
<application
   android:name=".MyApplication"
   <!-- ... ->
</application>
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


