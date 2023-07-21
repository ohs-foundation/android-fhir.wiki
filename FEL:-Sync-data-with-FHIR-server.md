There are two ways to synchronize with a FHIR server: **one-time sync** to trigger a sync job on user demand, or **schedule a periodic sync job** that will synchronize automatically with the FHIR server.

## Initial setup

### Server requirements

Sync uses http `PUT` to create resources and `PATCH` to update. The FHIR server you are syncing with must support the [optional capability to allow clients to `PUT` resources to locations that don't yet exist](https://www.hl7.org/fhir/http.html#upsert).

### Add necessary prerequisites

Add `work-runtime-ktx` as a dependency to your module's app-level `build.gradle` file, typically `app/build.gradle`:

```kotlin
dependencies {
  // ...
  implementation("androidx.work:work-runtime-ktx:2.8.1")
}
```

Also include the Internet permission in your application's manifest (`AndroidManifest.xml`):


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

If you are syncing to a FHIR server, you must include a `ServerConfiguration` with at least the `baseUrl` set with the URL of the server to sync with, as part of the [`FhirEngineConfiguration`](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/FhirEngineProvider.kt#L106):

```kotlin
FhirEngineProvider.init(
  FhirEngineConfiguration(
    enableEncryptionIfSupported = true,
    RECREATE_AT_OPEN,
    ServerConfiguration("https://hapi.fhir.org/baseR4/"),
  )
)
```

The [`ServerConfiguration`](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/FhirEngineProvider.kt#L143) takes in other parameters as well:

```kotlin
data class ServerConfiguration(
  /** Url of the remote FHIR server. */
  val baseUrl: String,
  /** A configuration to provide the network connection parameters. */
  val networkConfiguration: NetworkConfiguration = NetworkConfiguration(),
  /** An [HttpAuthenticator] for providing HTTP authorization header. */
  val authenticator: HttpAuthenticator? = null,
  /** Logs the communication between the engine and the remote server. */
  val httpLogger: HttpLogger = HttpLogger.NONE
)
```

You may provide a [`NetworkConfiguration`](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/FhirEngineProvider.kt#L158) to adjust various network connection parameters. These parameters are:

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

The `ServerConfiguration` config also supports OAuth 2.0 Bearer Token authentication. To use it, implement the [`HttpAuthenticator`](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/sync/HttpAuthenticator.kt#L33) interface using the [HttpAuthenticationMethod.Bearer](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/sync/HttpAuthenticator.kt#L52) function, which should return the bearer token string required by the server. It will be added to the header of all requests.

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
          networkConfiguration = NetworkConfiguration(uploadWithGzip = true),
          authenticator = { HttpAuthenticationMethod.Bearer("mySecureToken") }
        )
```

### Implement a subclass of DownloadWorkManager

Next, provide an implementation of `DownloadWorkManager`.

See [`TimestampBasedDownloadWorkManagerImpl`](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/data/TimestampBasedDownloadWorkManagerImpl.kt) from the demo app for an example implementation.


### Implement a subclass of FhirSyncWorker

Finally, provide an implementation of `FhirSyncWorker`. 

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

See [`DemoFhirSyncWorker`](https://github.com/google/android-fhir/blob/master/demo/src/main/java/com/google/android/fhir/demo/data/DemoFhirSyncWorker.kt) from the demo app for an example implementation.


## Sync

Once you have set up your FhirSyncWorker, you can can start syncing with a remote server. To trigger a user-initiated sync, you can use the [Sync.oneTimeSync](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/sync/Sync.kt#L54) API:

```kotlin
Sync.oneTimeSync<FhirPeriodicSyncWorker>(applicationContext)
```

if you would like to collect the state of SyncJobStatus as it updates, you can collect the job like this:

```kotlin
CoroutineScope.launch {
  Sync.oneTimeSync<DemoFhirSyncWorker>(applicationContext)
    .shareIn(this, SharingStarted.Eagerly, 0)
    .collect {  /* Handle SyncJobStatus here */ }
}
```

We can also sync at repeated intervals with a remote server as well, by using the [Sync.periodicSync](https://github.com/google/android-fhir/blob/master/engine/src/main/java/com/google/android/fhir/sync/Sync.kt#L80) API:

```kotlin
Sync.periodicSync<DemoFhirSyncWorker>(applicationContext, PeriodicSyncConfiguration(
  syncConstraints = Constraints.Builder().build(),
  repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
)
```

Similar to the oneTimeSync API, we can also collect the SyncJobStatus as well:

```kotlin
CoroutineScope.launch {
  Sync.periodicSync<DemoFhirSyncWorker>(
      application.applicationContext,
      periodicSyncConfiguration =
        PeriodicSyncConfiguration(
          syncConstraints = Constraints.Builder().build(),
              repeat = RepeatInterval(interval = 15, timeUnit = TimeUnit.MINUTES)
        )
    )
    .shareIn(this, SharingStarted.Eagerly, 10)
    .collect { /**Handle SyncJobStatus Here*/ }
}
```

Under the hood, both Sync APIs use the WorkManager library. To read more about the WorkManager library, check out the docs [here](https://developer.android.com/reference/androidx/work/WorkManager)