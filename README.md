<img src="https://massets.appsflyer.com/wp-content/uploads/2018/06/20092440/static-ziv_1TP.png" width="400">

# Android Purchase Connector

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/AppsFlyerSDK/appsflyer-android-purchase-connector/blob/main/LICENSE)
[![Release Artifacts](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fart.af-sdk.io%2Fandroid%2Fmaven%2Fcom%2Fappsflyer%2Fpurchase-connector%2Fmaven-metadata.xml&label=Release%20Artifacts)](https://art.af-sdk.io/android/maven/com/appsflyer/purchase-connector/maven-metadata.xml)

The AppsFlyer Purchase Connector observes Google Play Billing transactions in your app, sends them to AppsFlyer for validation, and logs in-app purchase and subscription revenue automatically.

🛠 For optimal support, please submit any issues to support@appsflyer.com.

> *When submitting an issue, please include your AppsFlyer sign-up (account) email, your app ID, reproduction steps, logs, code snippets, and any other relevant information.*

<!-- TOC start -->
## Contents
* [Requirements](#plugin-build-for)
* [Version Compatibility](#important-note)
* [Migrating From 2.3.x to 2.4.0](#migration)
* [Adding the Connector to Your Project](#install-connector)
* [Basic Integration](#basic-integration)
    + [Create and Configure the Builder](#create-instance)
    + [Log Subscriptions](#log-subscriptions)
    + [Log In-App Purchases](#log-inapps)
    + [Build the PurchaseClient](#build)
    + [Start Observing Transactions](#start)
    + [Stop Observing Transactions](#stop)
* [Add Custom Parameters to Purchase Events](#data-source)
    + [Subscription Purchase Event Data Source](#ars-data-source)
    + [In-App Purchase Event Data Source](#inapps-data-source)
* [Receive Validation Results](#validation-callbacks)
    + [Subscription Validation Result Listener](#ars-validation-callbacks)
    + [In-App Validation Result Listener](#inapps-validation-callbacks)
* [Testing the Integration](#testing)
* [Troubleshooting](#troubleshooting)
* [Full Code Example](#example)
<!-- TOC end -->

<a id="plugin-build-for"></a>
## Requirements

Purchase Connector 2.4.0 requires:

- AppsFlyer Android SDK **7.0.0** or later, added to your app separately (see [Adding the Connector to Your Project](#install-connector))
- Google Play Billing Library **9.x.x**
- Android API level (`minSdk`) **23** or later

<a id="important-note"></a>
## ⚠️ Version Compatibility

Each Purchase Connector version works only with specific versions of the AppsFlyer SDK and the Google Play Billing Library:

| Purchase Connector Version | Supported AppsFlyer SDK Versions | Supported Billing Library Versions | Min Android API (`minSdk`) |
|----------------------------|----------------------------------|------------------------------------|----------------------------|
| v2.0.0                     | v6.12.2 - v6.14.3                | v5.x.x                             | 21                         |
| v2.0.1                     | v6.12.2 - v6.14.3                | v5.x.x - v7.x.x                    | 21                         |
| v2.1.0                     | v6.15.0 and later                | v5.x.x - v7.x.x                    | 21                         |
| v2.1.1                     | v6.15.0 and later                | v5.x.x - v7.x.x                    | 21                         |
| v2.1.2                     | v6.15.0 and later                | v5.x.x - v7.x.x                    | 21                         |
| v2.2.0                     | v6.15.0 and later                | v8.x.x                             | 21                         |
| v2.3.0                     | v7.0.0 and later                 | v8.x.x                             | 21                         |
| **v2.4.0** (latest)        | v7.0.0 and later                 | v9.x.x                             | 23                         |

Google Play Billing Library 9 is not backward compatible with version 8. Choose the connector version that matches the Billing Library version your app uses:
- Billing Library **9.x.x** → Purchase Connector **2.4.x**
- Billing Library **8.x.x** → Purchase Connector **2.3.x**

<a id="migration"></a>
## Migrating From 2.3.x to 2.4.0

Version 2.4.0 adds support for Google Play Billing Library 9. Before you upgrade:

1. **Upgrade the Billing Library to 9.x.x.** Purchase Connector 2.4.0 doesn't work with Billing Library 8. If your app has to stay on Billing Library 8, keep Purchase Connector 2.3.x.
2. **Set `minSdk` to 23 or higher.** Billing Library 9 requires API level 23, so the build fails at manifest merge if your app's `minSdk` is lower.
3. **Add the AppsFlyer Maven repository.** Purchase Connector 2.4.0 and later are published to `https://art.af-sdk.io/android/maven/`, not to Maven Central. See [step 1](#install-connector) below.

The Purchase Connector API is unchanged, so your connector integration code stays the same. Your own Billing Library code may still need changes for Billing Library 9; see Google's [Play Billing Library release notes](https://developer.android.com/google/play/billing/release-notes).

<a id="install-connector"></a>
## Adding the Connector to Your Project

### 1. Add the AppsFlyer Maven repository

Starting from version **2.4.0**, the Purchase Connector is published to the AppsFlyer Maven repository (not to Maven Central). Add the repository to your `settings.gradle` (or `settings.gradle.kts`) file:

* Groovy (`settings.gradle`)
```groovy
dependencyResolutionManagement {
    repositories {
        google()
        maven { url "https://art.af-sdk.io/android/maven/" }
        mavenCentral()
    }
}
```

* Kotlin DSL (`settings.gradle.kts`)
```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        maven { url = uri("https://art.af-sdk.io/android/maven/") }
        mavenCentral()
    }
}
```

If your project declares repositories in the root `build.gradle` file instead (`allprojects { repositories { ... } }`), add the same `maven { ... }` line there.

### 2. Add the dependencies

The connector doesn't bring the AppsFlyer SDK or the Billing Library into your app. Add all three to your app module's `build.gradle` (or `build.gradle.kts`) file:

* Groovy (`build.gradle`)
```groovy
dependencies {
    // AppsFlyer SDK 7.0.0 or later
    implementation platform('com.appsflyer:af-android-sdk-bom:7.0.0')
    implementation 'com.appsflyer:af-android-sdk'

    // Purchase Connector
    implementation 'com.appsflyer:purchase-connector:2.4.0'

    // Google Play Billing Library 9.x.x
    implementation 'com.android.billingclient:billing:9.0.0'
}
```

* Kotlin DSL (`build.gradle.kts`)
```kotlin
dependencies {
    // AppsFlyer SDK 7.0.0 or later
    implementation(platform("com.appsflyer:af-android-sdk-bom:7.0.0"))
    implementation("com.appsflyer:af-android-sdk")

    // Purchase Connector
    implementation("com.appsflyer:purchase-connector:2.4.0")

    // Google Play Billing Library 9.x.x
    implementation("com.android.billingclient:billing:9.0.0")
}
```

For Billing Library 8.x.x, use Purchase Connector 2.3.x instead (see [Version Compatibility](#important-note)).

### 3. ProGuard / R8

The connector ships its own consumer keep rules, so no extra configuration is needed. If your build doesn't apply library consumer rules, add at least the following rules to your `proguard-rules.pro` file:

```proguard
-keep class com.appsflyer.** { *; }
-keep class kotlin.jvm.internal.Intrinsics { *; }
-keep class kotlin.collections.** { *; }
```

<a id="basic-integration"></a>
## Basic Integration

The integration has four steps. Do them in this order, preferably in your `Application.onCreate()`:

1. Create a `PurchaseClient.Builder`.
2. Configure it: enable logging and, optionally, add [custom parameters](#data-source) and [validation listeners](#validation-callbacks).
3. Call `build()` and keep a reference to the returned `PurchaseClient`.
4. Call `startObservingTransactions()` right after the AppsFlyer SDK's `start`.

> ⚠️ **Logging is off by default.** If you don't call `logSubscriptions(true)` and/or `autoLogInApps(true)`, the connector observes transactions but sends nothing to AppsFlyer.

> ⚠️ **Configure the builder before calling `build()`.** Builder settings applied after `build()` have no effect on the client that was already built.

<a id="create-instance"></a>
### Create and Configure the Builder

* Kotlin
```kotlin
val builder = PurchaseClient.Builder(context, Store.GOOGLE)
```

* Java
```java
PurchaseClient.Builder builder = new PurchaseClient.Builder(context, Store.GOOGLE);
```

<a id="log-subscriptions"></a>
### Log Subscriptions

Enables automatic logging of subscription purchases. Pass `true` to enable, `false` to disable. Disabled by default.

* Kotlin
```kotlin
builder.logSubscriptions(true)
```

* Java
```java
builder.logSubscriptions(true);
```

<a id="log-inapps"></a>
### Log In-App Purchases

Enables automatic logging of one-time (in-app) purchases. Pass `true` to enable, `false` to disable. Disabled by default.

* Kotlin
```kotlin
builder.autoLogInApps(true)
```

* Java
```java
builder.autoLogInApps(true);
```

<a id="build"></a>
### Build the PurchaseClient

Call `build()` after the builder is fully configured.

**Keep a reference to the returned `PurchaseClient`, for example as a field of your `Application` class.** If the object isn't kept, it can lead to unexpected behavior and memory leaks.

`build()` throws `SDKMissingException` if the AppsFlyer SDK isn't in your app (see [Troubleshooting](#troubleshooting)).

* Kotlin
```kotlin
afPurchaseClient = builder.build()
```

* Java
```java
afPurchaseClient = builder.build();
```

<a id="start"></a>
### Start Observing Transactions

Starts a listener that observes new billing transactions: new and existing subscriptions, and new in-app purchases.

> ⚠️ Call this right after the AppsFlyer SDK's [`start`](https://dev.appsflyer.com/hc/docs/integrate-android-sdk#starting-the-android-sdk) method, as early as possible, preferably in your `Application` class.

* Kotlin
```kotlin
afPurchaseClient.startObservingTransactions()
```

* Java
```java
afPurchaseClient.startObservingTransactions();
```

<a id="stop"></a>
### Stop Observing Transactions

Removes the listener and stops observing new transactions.

> ⚠️ You only need this if you want the connector to stop sending data to AppsFlyer, for example when the user opts out of data sharing. Otherwise, there is no reason to call it.
> If you do use it, call it right before the AppsFlyer SDK's [`stop`](https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#stop) API.

* Kotlin
```kotlin
afPurchaseClient.stopObservingTransactions()
```

* Java
```java
afPurchaseClient.stopObservingTransactions();
```

<a id="data-source"></a>
## Add Custom Parameters to Purchase Events

A data source lets you add your own parameters to the purchase data before the connector sends it to AppsFlyer. The connector calls `onNewPurchases` with the list of new purchases and adds the map you return to the request as additional parameters.

- The callback runs on a background thread. Keep it fast and don't touch the UI from it.
- Use values that can be serialized to JSON: `String`, numbers, `Boolean`, or nested `Map`/`List` of these.
- Register the data source on the builder before calling `build()`.

<a id="ars-data-source"></a>
### Subscription Purchase Event Data Source

* Kotlin
```kotlin
builder.setSubscriptionPurchaseEventDataSource { purchaseEvents ->
    mapOf(
        "some_key" to "some value",
        "purchases_count" to purchaseEvents.size
    )
}
```

* Java
```java
builder.setSubscriptionPurchaseEventDataSource(purchaseEvents -> {
    Map<String, Object> params = new HashMap<>();
    params.put("some_key", "some value");
    params.put("purchases_count", purchaseEvents.size());
    return params;
});
```

<a id="inapps-data-source"></a>
### In-App Purchase Event Data Source

* Kotlin
```kotlin
builder.setInAppPurchaseEventDataSource { purchaseEvents ->
    mapOf(
        "some_key" to "some value",
        "purchases_count" to purchaseEvents.size
    )
}
```

* Java
```java
builder.setInAppPurchaseEventDataSource(purchaseEvents -> {
    Map<String, Object> params = new HashMap<>();
    params.put("some_key", "some value");
    params.put("purchases_count", purchaseEvents.size());
    return params;
});
```

<a id="validation-callbacks"></a>
## Receive Validation Results

Register listeners to find out whether AppsFlyer validated each purchase.

| Listener method | When it's called |
|-----------------|------------------|
| `onResponse(result)` | AppsFlyer servers returned `200 OK`. `result` is a map with one entry per purchase. An invalid purchase is still a successful response: it arrives here with `success == false`. |
| `onFailure(result: String, error: Throwable?)` | A network error occurred, or the server returned a non-`200` response. |

Each entry in the `onResponse` map holds:

| Field | Subscriptions (`SubscriptionValidationResult`) | In-app purchases (`InAppPurchaseValidationResult`) |
|-------|------------------------------------------------|----------------------------------------------------|
| `success` | `true` if the purchase was validated | `true` if the purchase was validated |
| Purchase details (when `success` is `true`) | `subscriptionPurchase` | `productPurchase` |
| `failureData` (when `success` is `false`) | Status and description of the failure | Status and description of the failure |

> ⚠️ Listeners can be called on a background thread. Switch to the main thread before updating the UI.

<a id="ars-validation-callbacks"></a>
### Subscription Validation Result Listener

* Kotlin
```kotlin
builder.setSubscriptionValidationResultListener(object :
    PurchaseClient.SubscriptionPurchaseValidationResultListener {
    override fun onResponse(result: Map<String, SubscriptionValidationResult>?) {
        result?.forEach { (key, validation) ->
            if (validation.success) {
                Log.d(TAG, "[PurchaseConnector]: Subscription $key was validated successfully")
                Log.d(TAG, validation.subscriptionPurchase.toString())
            } else {
                Log.d(TAG, "[PurchaseConnector]: Subscription $key wasn't validated successfully")
                Log.d(TAG, validation.failureData.toString())
            }
        }
    }

    override fun onFailure(result: String, error: Throwable?) {
        Log.d(TAG, "[PurchaseConnector]: Validation failed: $result", error)
    }
})
```

* Java
```java
builder.setSubscriptionValidationResultListener(new PurchaseClient.SubscriptionPurchaseValidationResultListener() {
    @Override
    public void onResponse(@Nullable Map<String, ? extends SubscriptionValidationResult> result) {
        if (result == null) {
            return;
        }
        for (Map.Entry<String, ? extends SubscriptionValidationResult> entry : result.entrySet()) {
            SubscriptionValidationResult validation = entry.getValue();
            if (validation.getSuccess()) {
                Log.d(TAG, "[PurchaseConnector]: Subscription " + entry.getKey() + " was validated successfully");
                Log.d(TAG, String.valueOf(validation.getSubscriptionPurchase()));
            } else {
                Log.d(TAG, "[PurchaseConnector]: Subscription " + entry.getKey() + " wasn't validated successfully");
                Log.d(TAG, String.valueOf(validation.getFailureData()));
            }
        }
    }

    @Override
    public void onFailure(@NonNull String result, @Nullable Throwable error) {
        Log.d(TAG, "[PurchaseConnector]: Validation failed: " + result, error);
    }
});
```

<a id="inapps-validation-callbacks"></a>
### In-App Validation Result Listener

* Kotlin
```kotlin
builder.setInAppValidationResultListener(object :
    PurchaseClient.InAppPurchaseValidationResultListener {
    override fun onResponse(result: Map<String, InAppPurchaseValidationResult>?) {
        result?.forEach { (key, validation) ->
            if (validation.success) {
                Log.d(TAG, "[PurchaseConnector]: In-app purchase $key was validated successfully")
                Log.d(TAG, validation.productPurchase.toString())
            } else {
                Log.d(TAG, "[PurchaseConnector]: In-app purchase $key wasn't validated successfully")
                Log.d(TAG, validation.failureData.toString())
            }
        }
    }

    override fun onFailure(result: String, error: Throwable?) {
        Log.d(TAG, "[PurchaseConnector]: Validation failed: $result", error)
    }
})
```

* Java
```java
builder.setInAppValidationResultListener(new PurchaseClient.InAppPurchaseValidationResultListener() {
    @Override
    public void onResponse(@Nullable Map<String, ? extends InAppPurchaseValidationResult> result) {
        if (result == null) {
            return;
        }
        for (Map.Entry<String, ? extends InAppPurchaseValidationResult> entry : result.entrySet()) {
            InAppPurchaseValidationResult validation = entry.getValue();
            if (validation.getSuccess()) {
                Log.d(TAG, "[PurchaseConnector]: In-app purchase " + entry.getKey() + " was validated successfully");
                Log.d(TAG, String.valueOf(validation.getProductPurchase()));
            } else {
                Log.d(TAG, "[PurchaseConnector]: In-app purchase " + entry.getKey() + " wasn't validated successfully");
                Log.d(TAG, String.valueOf(validation.getFailureData()));
            }
        }
    }

    @Override
    public void onFailure(@NonNull String result, @Nullable Throwable error) {
        Log.d(TAG, "[PurchaseConnector]: Validation failed: " + result, error);
    }
});
```

<a id="testing"></a>
## Testing the Integration

Purchases are validated against the **production** environment by default. While you test your [Google Play Billing Library integration](https://developer.android.com/google/play/billing/test) with test purchases, switch to the **sandbox** environment:

* Kotlin
```kotlin
// sandbox in debug builds, production in release builds
builder.setSandbox(BuildConfig.DEBUG)
```

* Java
```java
// sandbox in debug builds, production in release builds
builder.setSandbox(BuildConfig.DEBUG);
```

> ⚠️ Make sure the app you upload to the Play Store uses production (`setSandbox(false)`, or no `setSandbox` call). Tying the value to `BuildConfig.DEBUG` as shown above prevents shipping a sandbox build by mistake.

To check that the integration works:
1. Register the [validation listeners](#validation-callbacks) and log their results.
2. Make a test purchase with a [license tester](https://developer.android.com/google/play/billing/test#license-testers) account.
3. Look for the `[PurchaseConnector]` messages in Logcat. `onResponse` with `success == true` means AppsFlyer received and validated the purchase.

<a id="troubleshooting"></a>
## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| `build()` throws `SDKMissingException` | The AppsFlyer SDK isn't in your app. Add `com.appsflyer:af-android-sdk` (see [step 2](#install-connector)). |
| Gradle can't resolve `com.appsflyer:purchase-connector:2.4.0` | The AppsFlyer Maven repository is missing. Add `https://art.af-sdk.io/android/maven/` (see [step 1](#install-connector)). |
| Manifest merger fails with a `minSdk` error | Purchase Connector 2.4.0 and Billing Library 9 require `minSdk` 23. Raise `minSdk`, or stay on Purchase Connector 2.3.x with Billing Library 8. |
| Purchases are observed but nothing reaches AppsFlyer | Logging is off by default. Call `logSubscriptions(true)` and/or `autoLogInApps(true)` **before** `build()`. |
| Validation listeners are never called | Listeners must be set on the builder before `build()`, and `startObservingTransactions()` must be called. |

<a id="example"></a>
## Full Code Example

* Kotlin
```kotlin
class MyApplication : Application() {

    // Keep a reference to the PurchaseClient for the lifetime of the app
    private lateinit var afPurchaseClient: PurchaseClient

    override fun onCreate() {
        super.onCreate()

        // 1. Init and start the AppsFlyer SDK
        AppsFlyerLib.getInstance().apply {
            init("YOUR_DEV_KEY", null, this@MyApplication)
            start(this@MyApplication)
        }

        // 2. Create, configure, and build the Purchase Connector
        afPurchaseClient = PurchaseClient.Builder(this, Store.GOOGLE)
            // Enable automatic logging of subscriptions
            .logSubscriptions(true)
            // Enable automatic logging of in-app purchases
            .autoLogInApps(true)
            // Sandbox in debug builds, production in release builds
            .setSandbox(BuildConfig.DEBUG)
            // Optional: add custom parameters to subscription purchase data
            .setSubscriptionPurchaseEventDataSource { purchaseEvents ->
                mapOf("some_key" to "some value", "purchases_count" to purchaseEvents.size)
            }
            // Optional: add custom parameters to in-app purchase data
            .setInAppPurchaseEventDataSource { purchaseEvents ->
                mapOf("some_key" to "some value", "purchases_count" to purchaseEvents.size)
            }
            // Optional: receive subscription validation results
            .setSubscriptionValidationResultListener(object :
                PurchaseClient.SubscriptionPurchaseValidationResultListener {
                override fun onResponse(result: Map<String, SubscriptionValidationResult>?) {
                    result?.forEach { (key, validation) ->
                        if (validation.success) {
                            Log.d(TAG, "[PurchaseConnector]: Subscription $key was validated successfully")
                        } else {
                            Log.d(TAG, "[PurchaseConnector]: Subscription $key wasn't validated: ${validation.failureData}")
                        }
                    }
                }

                override fun onFailure(result: String, error: Throwable?) {
                    Log.d(TAG, "[PurchaseConnector]: Validation failed: $result", error)
                }
            })
            // Optional: receive in-app purchase validation results
            .setInAppValidationResultListener(object :
                PurchaseClient.InAppPurchaseValidationResultListener {
                override fun onResponse(result: Map<String, InAppPurchaseValidationResult>?) {
                    result?.forEach { (key, validation) ->
                        if (validation.success) {
                            Log.d(TAG, "[PurchaseConnector]: In-app purchase $key was validated successfully")
                        } else {
                            Log.d(TAG, "[PurchaseConnector]: In-app purchase $key wasn't validated: ${validation.failureData}")
                        }
                    }
                }

                override fun onFailure(result: String, error: Throwable?) {
                    Log.d(TAG, "[PurchaseConnector]: Validation failed: $result", error)
                }
            })
            .build()

        // 3. Start observing transactions right after the SDK's start
        afPurchaseClient.startObservingTransactions()
    }

    companion object {
        private const val TAG = "MyApplication"
    }
}
```

* Java
```java
public class MyApplication extends Application {

    private static final String TAG = "MyApplication";

    // Keep a reference to the PurchaseClient for the lifetime of the app
    private PurchaseClient afPurchaseClient;

    @Override
    public void onCreate() {
        super.onCreate();

        // 1. Init and start the AppsFlyer SDK
        AppsFlyerLib.getInstance().init("YOUR_DEV_KEY", null, this);
        AppsFlyerLib.getInstance().start(this);

        // 2. Create, configure, and build the Purchase Connector
        afPurchaseClient = new PurchaseClient.Builder(this, Store.GOOGLE)
                // Enable automatic logging of subscriptions
                .logSubscriptions(true)
                // Enable automatic logging of in-app purchases
                .autoLogInApps(true)
                // Sandbox in debug builds, production in release builds
                .setSandbox(BuildConfig.DEBUG)
                // Optional: add custom parameters to subscription purchase data
                .setSubscriptionPurchaseEventDataSource(purchaseEvents -> {
                    Map<String, Object> params = new HashMap<>();
                    params.put("some_key", "some value");
                    params.put("purchases_count", purchaseEvents.size());
                    return params;
                })
                // Optional: add custom parameters to in-app purchase data
                .setInAppPurchaseEventDataSource(purchaseEvents -> {
                    Map<String, Object> params = new HashMap<>();
                    params.put("some_key", "some value");
                    params.put("purchases_count", purchaseEvents.size());
                    return params;
                })
                // Optional: receive subscription validation results
                .setSubscriptionValidationResultListener(new PurchaseClient.SubscriptionPurchaseValidationResultListener() {
                    @Override
                    public void onResponse(@Nullable Map<String, ? extends SubscriptionValidationResult> result) {
                        if (result == null) {
                            return;
                        }
                        for (Map.Entry<String, ? extends SubscriptionValidationResult> entry : result.entrySet()) {
                            if (entry.getValue().getSuccess()) {
                                Log.d(TAG, "[PurchaseConnector]: Subscription " + entry.getKey() + " was validated successfully");
                            } else {
                                Log.d(TAG, "[PurchaseConnector]: Subscription " + entry.getKey() + " wasn't validated: " + entry.getValue().getFailureData());
                            }
                        }
                    }

                    @Override
                    public void onFailure(@NonNull String result, @Nullable Throwable error) {
                        Log.d(TAG, "[PurchaseConnector]: Validation failed: " + result, error);
                    }
                })
                // Optional: receive in-app purchase validation results
                .setInAppValidationResultListener(new PurchaseClient.InAppPurchaseValidationResultListener() {
                    @Override
                    public void onResponse(@Nullable Map<String, ? extends InAppPurchaseValidationResult> result) {
                        if (result == null) {
                            return;
                        }
                        for (Map.Entry<String, ? extends InAppPurchaseValidationResult> entry : result.entrySet()) {
                            if (entry.getValue().getSuccess()) {
                                Log.d(TAG, "[PurchaseConnector]: In-app purchase " + entry.getKey() + " was validated successfully");
                            } else {
                                Log.d(TAG, "[PurchaseConnector]: In-app purchase " + entry.getKey() + " wasn't validated: " + entry.getValue().getFailureData());
                            }
                        }
                    }

                    @Override
                    public void onFailure(@NonNull String result, @Nullable Throwable error) {
                        Log.d(TAG, "[PurchaseConnector]: Validation failed: " + result, error);
                    }
                })
                .build();

        // 3. Start observing transactions right after the SDK's start
        afPurchaseClient.startObservingTransactions();
    }
}
```
