There are two ways to synchronize with a FHIR server: **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

## Initial setup

### Server requirements

Sync uses http `PUT` to create resources and `PATCH` to update. The FHIR server you are syncing with must support the [optional capability to allow clients to `PUT` resources to locations that don't yet exist](https://www.hl7.org/fhir/http.html#upsert).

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

If you are syncing to a FHIR server, you must include a `ServerConfiguration` with at least the `baseUrl` set with the URL of the server to sync with, as part of the `FhirEngineConfiguration`:

```kotlin
FhirEngineProvider.init(
  FhirEngineConfiguration(
    enableEncryptionIfSupported = true,
    RECREATE_AT_OPEN,
    ServerConfiguration("https://hapi.fhir.org/baseR4/"),
  )
)
```

The `ServerConfiguration` takes in other parameters as well:

```kotlin
data class ServerConfiguration(
  /** Url of the remote FHIR server. */
  val baseUrl: String,
  /** A configuration to provide the network connection parameters. */
  val networkConfiguration: NetworkConfiguration = NetworkConfiguration(),
  /**
   * An [Authenticator] for supplying any auth token that may be necessary to communicate with the
   * server
   */
  val authenticator: Authenticator? = null,
  /** Logs the communication between the engine and the remote server. */
  val httpLogger: HttpLogger = HttpLogger.NONE
)
```

You may provide a `NetworkConfiguration` to adjust various network connection parameters. These parameters are:

```kotlin
data class NetworkConfiguration(
  /** Connection timeout (in seconds). The default is 10 seconds. */
  val connectionTimeOut: Long = 10,
  /** Read timeout (in seconds) for network connection. The default is 10 seconds. */
  val readTimeOut: Long = 10,
  /** Write timeout (in seconds) for network connection. The default is 10 seconds. */
  val writeTimeOut: Long = 10,
  /** Compresses requests when uploading to a server that supports gzip. */
  val uploadWithGzip: Boolean = false,
)
```

By default, `uploadWithGzip` is set to `false`. If you are uploading to Google Cloud FHIR Store or a HAPI FHIR Server, we recommend setting it to `true` as those two servers support gzip compression.
The `ServerConfiguration` config  also supports OAuth 2.0 Bearer Token authentication. To use it, implement the  `Authenticator` interface and its `getAccessToken()` function, which should return the bearer token string required by the server. It will be added to the header of all requests.

Finally, you can set the logging verbosity and format between the client and the server by setting the `httpLogger` parameter, which takes in an initialized `HttpLogger` class. 

Putting all this together, we can have a ServerConfiguration that looks like this:
```kotlin
        ServerConfiguration(
          "https://hapi.fhir.org/baseR4/",
          httpLogger =
            HttpLogger(
              HttpLogger.Configuration(
                if (BuildConfig.DEBUG) HttpLogger.Level.BODY else HttpLogger.Level.BASIC
              )
            ) { Timber.tag("App-HttpLog").d(it) },
          networkConfiguration = NetworkConfiguration(uploadWithGzip = true)
        )
```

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


## Sync once

Following are various strategies for syncing with a remote server once. You may wish to do so to trigger an initial sync on application launch, or for user-initiated syncs.

### Using FhirSyncWorker

```kotlin
Sync.oneTimeSync<FhirPeriodicSyncWorker>(applicationContext)
```

### Using a suspend function

```kotlin
CoroutineScope.launch {
  val result = Sync.oneTimeSync(applicationContext,
                                fhirEngine,
                                DownloadWorkManagerImpl(),
                                resolver = AcceptRemoteConflictResolver )
}
```

### Using a suspend function with shared flow

```kotlin
CoroutineScope.launch {
  val results = mutableListOf<State>()

  val flow = MutableSharedFlow<State>()
  val syncJob = Sync.basicSyncJob(applicationContext)
  val job = launch { flow.collect { /* Handle state here */ results.add(it) } }

  syncJob.run(
    fhirEngine,
    DownloadWorkManagerImpl(),
    AcceptRemoteConflictResolver,
    flow
  )

  job.cancel()
}
```

## Sync periodically

Following are various strategies for continuously syncing with a remote server.

### Using FhirSyncWorker 

```kotlin
Sync.periodicSync<FhirPeriodicSyncWorker>(applicationContext, PeriodicSyncConfiguration(
  syncConstraints = Constraints.Builder().build(),
  repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
)
```

### Using FhirSyncWorker and collecting state as well

```kotlin
CoroutineScope.launch {
val job = Sync.basicSyncJob(applicationContext)
job.poll(
   PeriodicSyncConfiguration(
     syncConstraints = Constraints.Builder().build(),
     repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
   ),
   FhirPeriodicSyncWorker::class.java
 )
 .collect { /**Handle State Here*/ }
}
```

There are two ways to synchronize with a FHIR server, you can use **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

## Initial setup

### Server requirements

Sync uses http `PUT` to create resources and `PATCH` to update. The FHIR server you are syncing with must support the [optional capability to allow clients to `PUT` resources to locations that don't yet exist](https://www.hl7.org/fhir/http.html#upsert).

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


## Sync once

Following are various strategies for syncing with a remote server once. You may wish to do so to trigger an initial sync on application launch, or for user-initiated syncs.

### Using FhirSyncWorker

```kotlin
Sync.oneTimeSync<FhirPeriodicSyncWorker>(applicationContext)
```

### Using a suspend function

```kotlin
CoroutineScope.launch {
  val result = Sync.oneTimeSync(applicationContext,
                                fhirEngine,
                                DownloadWorkManagerImpl(),
                                resolver = AcceptRemoteConflictResolver )
}
```

### Using a suspend function with shared flow

```kotlin
CoroutineScope.launch {
  val results = mutableListOf<State>()

  val flow = MutableSharedFlow<State>()
  val syncJob = Sync.basicSyncJob(applicationContext)
  val job = launch { flow.collect { /* Handle state here */ results.add(it) } }

  syncJob.run(
    fhirEngine,
    DownloadWorkManagerImpl(),
    AcceptRemoteConflictResolver,
    flow
  )

  job.cancel()
}
```

## Sync periodically

Following are various strategies for continuously syncing with a remote server.

### Using FhirSyncWorker 

```kotlin
Sync.periodicSync<FhirPeriodicSyncWorker>(applicationContext, PeriodicSyncConfiguration(
  syncConstraints = Constraints.Builder().build(),
  repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
)
```

### Using FhirSyncWorker and collecting state as well

```kotlin
CoroutineScope.launch {
val job = Sync.basicSyncJob(applicationContext)
job.poll(
   PeriodicSyncConfiguration(
     syncConstraints = Constraints.Builder().build(),
     repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
   ),
   FhirPeriodicSyncWorker::class.java
 )
 .collect { /**Handle State Here*/ }
}
```