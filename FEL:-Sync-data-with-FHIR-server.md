There are two ways to synchronize with a FHIR server, you can use **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

## Initial setup

### Add necessary prerequisites

Add work-runtime-ktx as a dependency to your module's app-level build.gradle file, typically app/build.gradle:

```kotlin
dependencies {
  // ...
  implementation("androidx.work:work-runtime-ktx:2.7.1")
}
```

Also include the Internet permission in your application's manifest (AndroidManifest.xml):


```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

  <application ...>
    ...
  </application>
  <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```

### Provide a ServerConfiguration during FhirEngineProvider.init()

If you are syncing to a FHIR server, you must include a `ServerConfiguration` with at least the `baseUrl` set with the URL of the server to sync with.  

```kotlin
FhirEngineProvider.init(
  FhirEngineConfiguration(
    enableEncryptionIfSupported = true,
    RECREATE_AT_OPEN,
    ServerConfiguration("https://hapi.fhir.org/baseR4/")
  )
)
```

Optionally, you may provide a NetworkConfiguration to adjust various network connection parameters.

Sync also supports OAuth 2.0 Bearer Token authentication. To use it, create a subclass of `Authenticator` and implement the `getAccessToken()` function, which should return the bearer token string required by the server. It will be added to the header of all requests.

### Implement a subclass of DownloadWorkManager

Next, provide an implementation of DownloadWorkManager.

See [DownloadWorkManagerImpl](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/data/DownloadWorkManagerImpl.kt) from the demo app for an example implementation.


### Implement a subclass of FhirSyncWorker

Finally, provide an implementation of FhirSyncWorker. 

The class has 3 functions to implement:

*   `getDownloadWorkManager()` - this should return the implementation of `DownloadWorkManager` you created earlier.
*   `getConflictResolver()` - this controls how conflicts between the local and remote version of resources are resolved, and can be set to `AcceptLocalConflictResolver` if the local version should take precedence, or `AcceptRemoteConflictResolver` if the remote version should.
*   `getFhirEngine()` - this should return your application's `FhirEngine` instance.  

```kotlin
class FhirPeriodicSyncWorker(appContext: Context, workerParams: WorkerParameters) :
  FhirSyncWorker(appContext, workerParams) {

  override fun getDownloadWorkManager(): DownloadWorkManager {
    return DownloadWorkManagerImpl()
  }

  override fun getConflictResolver() = AcceptLocalConflictResolver

  override fun getFhirEngine() = FhirApplication.fhirEngine(applicationContext)
}

```

See [FhirPeriodicSyncWorker](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/data/FhirPeriodicSyncWorker.kt) from the demo app for an example implementation.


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
