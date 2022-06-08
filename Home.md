The Android FHIR SDK is a set of Kotlin libraries for building offline-capable, mobile-first healthcare applications using the HL7® FHIR® standard on Android.

Use the following table for documentation and resources to get started with each library in the SDK.

| Library              | Latest release                                                                                                                                                                                                                    | Code                                                                  | Wiki                                                                                | Codelab | Summary                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | - |
| Data Capture Library | [![Google Maven](https://badgen.net/maven/v/metadata-url/dl.google.com/dl/android/maven2/com/google/android/fhir/data-capture/maven-metadata.xml)](https://maven.google.com/web/index.html?#com.google.android.fhir:data-capture) | [code](https://github.com/google/android-fhir/tree/master/datacapture)| [wiki](https://github.com/google/android-fhir/wiki/Structured-Data-Capture-Library) | [codelab](https://github.com/google/android-fhir/tree/master/codelabs/datacapture)| Collect, validate, and process healthcare data on Android                           |
| FHIR Engine Library  | [![Google Maven](https://badgen.net/maven/v/metadata-url/dl.google.com/dl/android/maven2/com/google/android/fhir/engine/maven-metadata.xml)](https://maven.google.com/web/index.html?#com.google.android.fhir:engine)       | [code](https://github.com/google/android-fhir/tree/master/engine)     | [wiki](https://github.com/google/android-fhir/wiki/FHIR-Engine-Library)             | | Store and manage FHIR resources locally on Android and synchronize with FHIR server |
| Workflow Library     | [![Google Maven](https://badgen.net/maven/v/metadata-url/dl.google.com/dl/android/maven2/com/google/android/fhir/workflow/maven-metadata.xml)](https://maven.google.com/web/index.html?#com.google.android.fhir:workflow)     | [code](https://github.com/google/android-fhir/tree/master/workflow)   | [wiki](https://github.com/google/android-fhir/wiki/Workflow-Library)                | | Provide decision support and analytics in clinical workflow on Android including implementation of specific FHIR operations ($measure_evaluate and $apply) |

# Project information

* [Project roadmap](https://github.com/google/android-fhir/wiki/Roadmap)
* [Extensions](https://github.com/google/android-fhir/wiki/Extensions)
* [FAQs](https://github.com/google/android-fhir/wiki/FAQs)

# Resources

**FHIR and implementation guides**

* [HL7 FHIR](https://www.hl7.org/fhir/)
* [Structured Data Capture](http://hl7.org/fhir/us/sdc/)
* [Clinical Quality Lanugage (CQL)](https://cql.hl7.org/)

**More on mobile health landscape**

* [Digital Health Atlas](https://digitalhealthatlas.org/)
* [Global Goods Guidebook](https://digitalsquare.org/global-goods-guidebook)

**Communities**

* [Zulip FHIR chat](https://chat.fhir.org/) has the following streams that are relevant to this codebase:
   * [#android](https://chat.fhir.org/#narrow/stream/276344-android)
   * [#implementers](https://chat.fhir.org/#narrow/stream/179166-implementers)
   * [#questionnaire](https://chat.fhir.org/#narrow/stream/179255-questionnaire) for the SDC library and gallery