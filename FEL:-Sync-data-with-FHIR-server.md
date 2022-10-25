There are two ways to synchronize with a FHIR server, you can use **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

In both cases, you need to provide an implementation of FhirSyncWorker:

* Define a Workmanager Worker by extending FhirSyncWorker and providing this worker to one of the many Sync.kt apis. 
* Application can do a one time sync by calling Sync.oneTimeSync
Or ask the engine to regularly sync at given intervals by calling Sync.periodicSync.
* getFhirEngine() returns the fhir engine instance you created earlier
* getDataSource() implements the DataSource interface that specifies how the server returns data.

To implement the worker, you must import `work-runtime-ktx`:

```kotlin
implementation("androidx.work:work-runtime-ktx:2.7.1")
```

And declare Internet permission in `AndroidManifest.xml`:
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
