This section defines the process one goes through when making changes to any of the dependent libraries on the FHIR SDK. An example of a library is the [Workflow Library](https://github.com/google/android-fhir/wiki/Workflow-Library)


**Step 1** <br/>
Make changes, updates, edits on the library's codebase. <br/>
Make sure to update the [Releases.kt](https://github.com/google/android-fhir/blob/master/buildSrc/src/main/kotlin/Releases.kt) configuration file with a new _Version/Artifact ID_

**Step 2** <br/> 
Make a PR (pull request) with the above changes, request a code review

**Step 3** <br/> 
When PR is reviewed and merged - request for the artifact to be published on maven

**Step 4** <br/>
Update your/any dependent PR (PR using the library) with the new _Artifact ID_ and make/trigger the CI

**NB:** For a specific example on working with FHIR SDK's Common Library during development, see [Contributing#common-library](https://github.com/google/android-fhir/wiki/Contributing#common-library)