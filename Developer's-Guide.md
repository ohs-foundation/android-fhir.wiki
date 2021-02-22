# Set Up
* Kotlin indentation of 4 spaces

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
Spotless maintains the license headers for Java and Kotlin files. Use addlicense to maintain license headers in other files:

```
addlicense -c "Google LLC" -l apache .
```

# Code Reviews

The code can only be merged if all of the following requirements are met:
* Require approval from [code owners](https://github.com/google/android-fhir/blob/master/CODEOWNERS)
* Require status checks to pass before merging
* Require branches to be up to date before merging