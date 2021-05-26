# Add the FHIR engine dependency to your project

## Google Maven

To use the FHIR engine library, add the following to your `build.gradle` script:

```
dependencies {
    implementation 'com.google.android.fhir:engine:0.1.0-alpha01'
}
```

## Using a local build of the library

Assuming that the Project directory structure is Project/libs Project/app

1. Clone the android-fhir repository
2. Make the Project
3. Locate the aar eg: You will find the core.aar in android-fhir\core\build\outputs 
4. Copy the aar to the Project/libs directory 
5. edit build.gradle of the Project

```
allprojects {
    repositories {
        google()
        jcenter()
        flatDir {
            dirs '../libs'
        }
        
    }
}
```
And then you can import the library in your app / module by adding it as a dependency in the build.gradle (app)
    implementation(name:'aar_name', ext:'aar')

## Using snapshots

If you want to use an unreleased version of FHIR engine, you can do so by downloading the maven repository that is created in each build.

To acquire the maven repository, go the the [actions](https://github.com/google/android-fhir/actions) page, and click on the build you want.
In the build `artifacts` dropdown, you will find a `maven-repository.zip` file.
After downloading and extracting it to a local folder, you can add it to your gradle setup via:

```
repositories {
  maven {
    url "file:///<path to the unzipped folder>"
  }
}
```

These artifacts are versioned as a combination of the current version + buildid (e.g. `0.1.0-alpha01-build_123`). You can find the version in the zip file by checking the contents of it and update your build file to match that version.