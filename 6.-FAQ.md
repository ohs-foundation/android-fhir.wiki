This section contains answers to common questions about the SDK

1. [What is the scope of the FHIR SDK?](#1-what-is-the-scope-of-the-fhir-sdk)
2. [Do I have control of the data collected using the SDK?](#1-do-i-have-control-of-the-data-collected-using-the-sdk)
4. [Is the database encrypted?](#2-is-the-database-encrypted)
5. [How can I build cross-platform applications for Android and iOS?](#3-how-can-i-build-cross-platform-applications-for-android-and-ios)
6. [What applications currently use the SDK?](#4-what-applications-currently-use-the-sdk)

## 1. What is in/out of scope of the FHIR SDK?

In the SDK:

* Implementation of the FHIR specification relevant for mobile health use cases
* Helper methods for common implementation scenarios that are implementer agnostic
* Requires use of an authenticated client to communicate with a FHIR server
* Encryption of data within the SQLite DB at rest (using standard Android encryption)

Not in the SDK:

* Custom implementation requirements: these should be in implementer specific libraries
* Creation of an Authenticated client: assume server side implementation with client side tokens. 
* Authorization: rules around what resources a specific user should have access to are applied server side.

## 2. Do I have control of the data collected using the SDK?

The Android FHIR SDK stores data on device in a SQLite database and can be configured to sync the data with a FHIR server specified by the application. The choice of storage (on-prem or cloud based) is up to the individual implementation. Currently the sync has been tested with HAPI FHIR server.

## 3. How is data encrypted?

Data in the SQLite database is **encrypted at rest** using standard Android device encryption. We are currently looking at support for SQLCipher.

There is no limitation on supporting **encryption in transit** and this is recommended best practice for implementers to put in place

## 4. How can I build cross-platform applications for Android and iOS?
The Android FHIR SDK is designed for the Android OS. There are currently no plans to support iOS.

## 5. What applications currently use the SDK?
We have an active community of developers that are in the process of building applications using the FHIR SDK. 