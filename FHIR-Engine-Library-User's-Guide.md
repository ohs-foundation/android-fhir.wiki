# Add FHIR Engine to your project

To use the FHIR engine library, add the following dependency to your build script:

```
dependencies {
  implementation("com.google.android.fhir:engine:0.1.0-alpha01")
}
```

Next, add the following block to the app-level build script:

```
android {
  packagingOptions {
    pickFirst("META-INF/ASL-2.0.txt")
    pickFirst("META-INF/LGPL-3.0.txt")
  }
}
```