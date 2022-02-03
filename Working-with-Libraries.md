This section defines the process one goes through when making changes to any of the dependent libraries on the FHIR SDK. An example of a library is the [Workflow Library](https://github.com/google/android-fhir/wiki/Workflow-Library)


**Step 1:** <br/>
Make changes, updates, edits on the library's codebase

**Step 2:** <br/> 
Make a PR (pull request) with the above changes

**Step 3:** <br/> 
When PR is reviewed and merged - artifact is published to maven

**Step 4:** <br/>
Update your application PR with the new _Artifact ID_ and make/trigger the CI for the PR

**NB:** For a specific example using FHIR SDK's Common Library, see [Contributing#common-library](https://github.com/google/android-fhir/wiki/Contributing#common-library)