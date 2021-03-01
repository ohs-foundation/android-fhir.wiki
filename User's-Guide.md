# Usage

To use the SDC library, add the following to your `build.gradle` script:

```
dependencies {
    implementation 'com.google.android.fhir:data-capture:0.1.0-alpha01'
}
```

# Customization
1. Dimensions defined in values/dimens.xml belonging to the SDC library can be overridden by defining `<dimen tools:override="true" name="item_name_in_SDC">"any_value"</dimen>` in the application values/dimens.xml file.

# Common build problems
1. Build failed java heap space

   Set `org.gradle.jvmargs=-Xmx2048m` in project gradle.properties . If it still fails you can further increase the memory.

2.  More than one file was found with OS independent path 'mozilla/public-suffix-list.txt'.

    Add this line to the packagingOptions in the build.gradle of you app

    `packagingOptions {
            exclude 'mozilla/public-suffix-list.txt'
        }`
