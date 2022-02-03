This section defines the process one goes through when making changes to any of the dependent libraries on the FHIR SDK. An example of a library is the [Workflow Library](https://github.com/google/android-fhir/wiki/Workflow-Library)


**Step 1** <br/>
Make changes, updates, edits on the library's codebase. Make sure to update the configuration file with a new version/artifact id

**Step 2** <br/> 
Make a PR (pull request) with the above changes

**Step 3** <br/> 
When PR is reviewed and merged - request for the artifact to be published to maven

**Step 4** <br/>
Update your application PR (Using the library) with the new _Artifact ID_ and make/trigger the CI

**NB:** For a specific example on working with FHIR SDK's Common Library during development, see [Contributing#common-library](https://github.com/google/android-fhir/wiki/Contributing#common-library)