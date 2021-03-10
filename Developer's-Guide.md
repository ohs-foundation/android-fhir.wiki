# Setup

## Kotlin coding conventions

The codebase follows [google-java-format](https://github.com/google/google-java-format). The reason that we have chosen to follow it instead of the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) is that google-java-format is strict and deterministic and therefore removes formatting concerns for developers altogether. Follow these steps to set up your Android Studio:

1. Install and configure the [ktfmt plugin](https://github.com/facebookincubator/ktfmt) in Android Studio by following these steps:
    1. Go to Android Studio's `Settings` (or `Preferences`), select the `Plugins` category, click the `Marketplace` tab, search for the `ktfmt` plugin, and click the `Install` button
    1. In Android Studio's `Settings` (or `Preferences`), select the `Editor` cateogry, select `ktfmt Settings`, tick `Enable ktfmt`, and change the `Code style` to `Google (Internal)`, and click `OK`
1. Configure Kotlin indentation to 2 spaces. Go to File -> Settings -> Editor -> Code Style -> Kotlin -> Tabs and Indents and set Tab size, Indent,and Continuation indent all three fields to four.
1. Import requirement is single name import. To set single name import, go to File -> Settings -> Editor -> Code Style -> Kotlin -> Imports and in Top-level Symbols section and in Java statics and Enum Members section select Use single name import option. Click Apply and OK. Now the right import option has been set.

Press Ctrl+Alt+l to auto indent lines or go to Code in Android Studio from Toolbar and select auto indent lines, both ways the code will be indented as per the required indentation

# Development

## Branch Naming

Create a new branch using the following naming convention:

```
intials/feature-name
```

For example:

```
jt/magic-button
```

# Testing

## Unit Tests

### Naming Conventions

We follow the following naming convention for our test cases:
```
methodName_conditionUnderTest_expectedBehavior
```

For example:
```
isNumberEven_one_shouldReturnFalse
isNumberEven_two_shouldReturnTrue
```

## Spotless
We use Spotless to maintain the Java/Kotlin coding style in the codebase. Run the following command to check the codebase:

```
./gradlew spotlessCheck
```

and run the following command to apply fixes to the violations:

```
./gradlew spotlessApply
```

## License Headers
Spotless maintains the license headers for Kotlin files. Use addlicense to maintain license headers in other files:

```
addlicense -c "Google LLC" -l apache .
```

# Code Reviews

PRs can only be merged if all of the following requirements are met:
* Require approval from [code owners](https://github.com/google/android-fhir/blob/master/CODEOWNERS)
* Require status checks to pass before merging
* Require branches to be up to date before merging