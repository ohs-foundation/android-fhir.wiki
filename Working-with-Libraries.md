This section defines the process one goes through when making changes to any of the dependent libraries on the FHIR SDK


**Step 1:** <br/>
Make changes, updates edits on the library codebase

**Step 2:** <br/> 
Make a pull request with the above changes

**Step 3:** <br/> 
When PR is reviewed and merged - artifact is published to maven

**Step 4:** <br/>
Update your application PR with the new artifact ID and make/trigger the CI for the PR

**NB:** For a specific example using the android fhir common library, see [Contributing#common-library](https://github.com/google/android-fhir/wiki/Contributing#common-library)