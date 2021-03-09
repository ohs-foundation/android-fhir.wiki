This page contains projects for the Google Summer of Code. Please refer to the application website for contacting the team.

# Projects
1. [CQL Library for Android](#cql-library-for-android)
2. [SDC Population](#sdc-population)
3. [FHIRPath Engine for FHIR Proto](#fhirpath-engine-for-fhir-proto)
4. [HAPI <> Proto conversion tool](#hapi--proto-conversion-tool)
5. [Sync strategy](#sync-strategy)
6. [FHIR protos module for HAPI FHIR Server](#fhir-protos-module-for-hapi-fhir-server)
7. [SDC View generator](#sdc-view-generator)
8. [P2P Sync](#p2p-sync)
9. [Android FHIR Client](#android-fhir-client)

***

# CQL Library for Android
## Description 
Clinical Quality Language (CQL) is a high-level, domain-specific language focused on clinical quality and targeted at enabling reporting and decision support. This project involves adapting the existing CQL package to support FHIR protos and the creation of a CQL library for use within the Android FHIR SDK and independently. 
## Expected outcomes
* CQL library on Android that is FHIR protos compatible
* Example code for using the CQL library
## Skills required / preferred
### Required:
* Android programming
### Preferred:
* Kotlin
* Knowledge of CQL and FHIR
* Interest in Healthcare interoperability
## Possible mentors
* Peter (Ona)
## Grading
* Medium

# SDC Population
## Description
The data capture library is a partial implementation of the FHIR SDC specification. This project will add the ability to populate a FHIR Questionnaire for viewing or editing following the SDC specification (ExpressionBased population).
## Expected outcomes
* Extension of the data capture library with support for population
## Skills required / preferred
### Required:
* Android development
* Android UI experience
### Preferred:
* Kotlin
* Familiarity with the FHIR spec
* Interest in Healthcare interoperability
## Possible mentors
* Peter (Ona)
## Grading
* Medium

# FHIRPath Engine for FHIR Proto
## Description
Create an implementation of the FHIRPath (http://hl7.org/fhirpath/) specification for the FHIR Proto project.
## Expected outcomes
* Java library that implements the FHIRPath specification. Documentation that explains how this library can be used.
## Skills required / preferred
### Required:
* Java
### Preferred:
* Kotlin
* Familiarity with the FHIR spec, FHIRPath
* Interest in Healthcare interoperability
## Possible mentors
* Ronald (Ona)
## Grading
* Medium

# HAPI <> Proto conversion tool
## Description
There is a need to be able to easily convert between HAPI structs and FHIR protos. This will, for example, allow HAPI commands to run on data stored in FHIR protos. This project will define the approach and implement a conversion tool.
## Expected outcomes
* Java library that converts HAPI structs to FHIR protos and example code demonstrating its use to execute CQL with HAPI against FHIR protos.
## Skills required / preferred
### Required:
* Java
### Preferred:
* Java reflection
* Kotlin
* Familiarity with the FHIR spec
## Possible mentors
* Jing (Google)
## Grading
* Medium

# Sync strategy
## Description
The sync strategy is critical for real world implementation and defines what patient records are sync'd to a particular users device and why.
As part of a deployment there will be some basic server side requirements including sync strategy. This project should define:
* Approaches to Syncing
* Different ways that patients can be grouped (using FHIR e.g.Care Team, Location, Practitioner)
## Expected outcomes
* Sample sync configurations
* POC that can be incorporated into a HAPI FHIR server side reference implementation (micro-service architecture - TBD)
## Skills required / preferred
### Required:
* Android development
## Preferred:
* Kotlin
* Networking
* Databases
* Knowledge of CQL and FHIR
* Interest in Healthcare interoperability
## Possible mentors
* Ronald (Ona) / Jing (Google)
## Grading
* Medium

# FHIR protos module for HAPI FHIR Server
## Description
To improve the performance of sync’ing between the Android SDK and a HAPI FHIR Server (most widely used open source server), we want to enable direct proto-buff communication between client and server. This project involves developing a module for the HAPI FHIR server to enable this.
## Expected outcomes
* Java module for HAPI FHIR to provide optional protobuf support
* Working prototype integrated into demo application
* Performance testing results
## Skills required / preferred
### Required:
* Java backend development experience
### Preferred:
* Knowledge of CQL and FHIR
* Interest in Healthcare interoperability
## Possible mentors
* Jing (Google) / Peter (Ona)
## Grading
* Medium

# SDC View generator
## Description
Returning data to the view for read-only purposes is a common type of request/action for mobile apps. This project will work on optimising the way in which data is extracted from the FHIR data model and presented back to the client side applications for rendering
## Expected outcomes
* A library that interprets FHIR data models to present data to for viewing to the user
* Establishes conventions for translating FHIR definitions into UI elements
## Skills required / preferred
### Required:
* Android development especially Android UI experience
### Preferred:
* Kotlin
* Knowledge of CQL and FHIR
* Interest in Healthcare interoperability
## Possible mentors
* Ronald (Ona)
## Grading
* Easy

# P2P Sync
## Description
The FHIR SDK will be required to work in environments where some users are offline for large periods and even sometimes permanently.
This project will entail developing P2P functionality into the SDK to ensure reliable and efficient transfer of data between devices over bluetooth or wifi.  This project will also need to explore how app configs can be synced via P2P and even potential app (APK) updates can be done via P2P.  
## Expected outcomes
* P2P API with reference app demonstrating reliable P2P sync using the Google Nearby API
* Ability to sync from user A to user B then have user B submit data to the server on behalf of user A and vice versa. 
## Skills required / preferred
### Required:
* Android development
### Preferred:
* Kotlin
* Google Nearby API
* Experience with sync strategies
## Possible mentors
* Ronald (Ona)
## Grading
* Medium / Hard

# Android FHIR Client
## Description
To encourage adoption of the Android FHIR SDK and the use of best practices around its implementation, develop a simple app with basic features using the FHIR SDK for other groups to build upon. Implement a set of commonly used patterns, such as user login, patienting listing, and questionnaire viewing
## Expected outcomes
* An open source repo implementing the Android FHIR SDK and common patterns for client applications
* An easy to demo APK with the latest features of the SDK
## Skills required / preferred
### Required:
* Android development especially Android UI experience
### Preferred:
* Kotlin
## Possible mentors
* Jing (Google) / Ronald (Ona)
## Grading
* Medium

