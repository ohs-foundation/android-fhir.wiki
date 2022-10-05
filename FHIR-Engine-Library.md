# Overview

The _FHIR Engine Library_ is a Kotlin library that makes it easy to manage FHIR resources on Android and synchronize them with FHIR servers.

Today, there are a growing number of tools and software libraries supporting the use of [FHIR](https://www.hl7.org/fhir/) on various platforms. However, developer support for FHIR on Android is still lacking. Typically, Android healthcare applications still use proprietary data models, and as a result, suffer from a lack of interoperability. The FHIR Engine Library addresses this problem by provding a set of APIs to help manage FHIR resources on Android, allowing easier integration with other software systems using FHIR. 

<p align="center">
[[fhir-engine-components.png|width=640px]]
</p>

<p align="center">
Figure 1: FHIR Engine Library components
</p>

## FHIR Engine Library components
The FHIR Engine library comprises an SQLLite database for offline storage of FHIR Resources and a suite of APIs (sync, search, data-access) for managing FHIR resources on the device.

**Local db for offline storage of FHIR resources**
* The backbone of the FHIR Engine Library is the **SQLite database** storing FHIR resources in serialized JSON format.
* Data stored in the on device storage is **stored securely** - see [encryption section](#database-encryption)
* The database has **indexes for enabling fast retrieval** of resources based on <index keys>

**FHIR Engine APIs**
- **Data Access API**: basic access to local FHIR resources, namely, the CRUD operations: create, read, update, and delete. This relies on the HAPI FHIR Structures libraries ([api docs](https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-structures-r4/) | [documentation](https://hapifhir.io/hapi-fhir/docs/model/working_with_resources.html))
- **Search API**: a Kotlin DSL (domain-specific language) for searching local FHIR resources
- **Sync API**: synchronizes local FHIR resources with a remote FHIR server/store (such as [HAPI FHIR](https://hapifhir.io/hapi-fhir//) or [Google Cloud Healthcare API](https://cloud.google.com/healthcare-api/docs/how-tos/fhir))

## Create a FHIR Engine

To obtain a reference to the FhirEngine we suggest to do the initialization of the Engine once in the Application class’s onCreate()

```
FhirEngineProvider.init(
 FhirEngineConfiguration(
   enableEncryptionIfSupported = true,
   RECREATE_AT_OPEN
 )
)

val fhirEngine = FhirEngineProvider.getInstance(this)
```

See  [FhirApplication.kt](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/FhirApplication.kt) in the demo app for more details.

# Sync data with FHIR server

There are two ways to synchronize with a FHIR server, you can use **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

In both cases, you need to provide an implementation of FhirSyncWorker:

* Define a Workmanager Worker by extending FhirSyncWorker and providing this worker to one of the many Sync.kt apis. 
* Application can do a one time sync by calling Sync.oneTimeSync
Or ask the engine to regularly sync at given intervals by calling Sync.periodicSync.
* getFhirEngine() returns the fhir engine instance you created earlier
* getDataSource() implements the DataSource interface that specifies how the server returns data.

For detailed implementation see https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/data/FhirPeriodicSyncWorker.kt

```
class FhirPeriodicSyncWorker(appContext: Context, workerParams: WorkerParameters) :
 FhirSyncWorker(appContext, workerParams) {

 override fun getDownloadManager(): DownloadManager {
   return DownloadManagerImpl()
 }

 override fun getFhirEngine() = FhirApplication.fhirEngine(applicationContext)

}
```

## To sync with the server one time:

1. Using FhirSyncWorker:
```
Sync.oneTimeSync<FhirPeriodicSyncWorker>(applicationContext)
```

2. Using a suspend function with shared flow:
```
CoroutineScope.launch {

 val  subscribeTo = MutableSharedFlow<State>()
 val job = launch { subscribeTo.collect { /**Handle State Here*/ } }
 val syncResult = Sync.basicSyncJob(getApplication()).run(fhirEngine, downloadManager, subscribeTo )
 job.cancel()
}
```

3. Using a suspend function:
```
CoroutineScope.launch {
 val result = Sync.oneTimeSync(applicationContext,fhirEngine,  downloadManager )
}
```

## Sync changes with Server periodically: 

1. Using FhirSyncWorker 
```
Sync.periodicSync<FhirPeriodicSyncWorker>(applicationContext, PeriodicSyncConfiguration(
 syncConstraints = Constraints.Builder().build(),
 repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
)
```

2. Using FhirSyncWorker and collecting state as well
```
CoroutineScope.launch {
Sync.basicSyncJob(applicationContext).poll(
   PeriodicSyncConfiguration(
     syncConstraints = Constraints.Builder().build(),
     repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
   ),
   FhirPeriodicSyncWorker::class.java
 )
 .collect { /**Handle State Here*/ }
}
```

# Privacy & Security

## Database encryption

In FHIREngine, by default, we utilize Android [encryption](https://source.android.com/security/encryption) and support Android 5.0 and above. This ensures data is always encrypted at rest.

On Android 6.0 or above, FHIREngine offers **additional** application level database encryption via SQLChiper.

To enable database encryption, you should invoke the `FhirEngineProvider#init(FhirEngineConfiguration)` in your `Application#onCreate` before creating any instance of `FhirEngine`. You can select one of the two database error handlings:

* `UNSPECIFIED`: All database errors will be propagated to the call site. The caller shall handle the database error on a case-by-case basis.
* `RECREATE_AT_OPEN`: If a database error occurs at open, automatically recreate the database. This strategy is **NOT** respected when opening a previously unencrypted database with an encrypted configuration or vice versa. An `IllegalStateException` is thrown instead.

Here is a code snippet of enabling database encryption with `RECREATE_AT_OPEN` error handling strategy:

```
FhirEngineProvider.init(
  FhirEngineConfiguration(
    enableEncryptionIfSupported = true,
    databaseErrorStrategy = RECREATE_AT_OPEN
  )
)
```

## Data safety
This library does not collect or share any personal or sensitive [user data](https://developer.android.com/guide/topics/data/collect-share) with any third party libraries or SDKs.

# Demo app

To demonstrate the capabilities of the FHIR Engine Library, we have created the *FHIR Engine Demo* app.

To run this app in Android Studio, [create a run/debug configuration](https://developer.android.com/studio/run/rundebugconfig) for the `demo` module using the [Android App](https://developer.android.com/studio/run/rundebugconfig#android-application) template and run the app using the configuration.

Alternatively, run the following command to build and install the debug APK on your device/emulator:

```
$ ./gradlew :demo:installDebug
```

The Demo app uses the [HAPI FHIR demo server](https://hapi.fhir.org/baseR4/) as the server to sync to and all data is visible to anyone on the internet. Do not use real data, or any data you would not want publicly visible.

The app filters for patients with `Patient.address.city = NAIROBI`. If creating a new patient in the app, set the **City** field to `NAIROBI` for it to show up in the **Registered Patients** list.