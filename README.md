# BillDog iOS SDK

[![GitHub Release](https://img.shields.io/github/v/release/billdogai/billdog-ios-spm?include_prereleases&label=beta)](https://github.com/billdogai/billdog-ios-spm/releases)
[![Xcode](https://img.shields.io/badge/Xcode-27.2+-orange.svg)](https://developer.apple.com/xcode/)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%2015+-blue.svg)](https://developer.apple.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-billdog.io%2Fdocs%2Fios-black)](https://billdog.io/docs/ios)

[BillDog](https://billdog.io) is an all-in-one Monetization, Engagement, and Data platform built for mobile applications. It combines **Paywalls & Billing**, **Product Analytics**, **Session Replay**, **In-App Messaging**, **Push**, and **Surveys** into a single package.

Current release: **`1.2.1-beta.2`**

---

## 🏗️ Architecture

This repository distributes the SDK as **binary XCFrameworks**. There are two products — pick exactly one per target:

| Product | Use when | Import |
| :--- | :--- | :--- |
| **`BillDogFull`** | You need paywalls, StoreKit purchases, offline caching, and the engagement suite. | `import BillDogFull` |
| **`BillDogEng`** | Engagement only — no paywalls, no purchase flow, no Lottie. It records the purchases your app makes with StoreKit and never finishes them. | `import BillDogEng` |

> **Each product ships as ONE Swift module.** Sub-module imports such as `import BillDogAnalytics` or `import BillDogPaywall` are **not** available to binary consumers — every public type lives in the single `BillDogFull` / `BillDogEng` module. A single import gives you the whole surface.

> **`BillDogFull` was called `BillDog` before `1.0.0-beta.2`.** The product and module were renamed because `BillDogPaywall` declares a `public class BillDog`, and a module of the same name made the binary unimportable ([swiftlang/swift#56573](https://github.com/swiftlang/swift/issues/56573)). **The class is unchanged** — `BillDog.shared.…` still works everywhere. Only the import moved:
> ```diff
> - import BillDog
> + import BillDogFull
> ```

> Link only one of the two products into a target, never both.

### Capability matrix

| Capability | `BillDogFull` | `BillDogEng` |
| :--- | :---: | :---: |
| **Core** — configuration, identity, consent, dynamic values | ✅ | ✅ |
| **Auth** — authentication, hosted auth cards, sessions, and token refresh | ✅ | ✅ |
| **Paywall** — SwiftUI native paywall rendering + StoreKit 2 purchases | ✅ | ❌ |
| **Caching** — offline-first paywall/survey/asset cache | ✅ | ❌ |
| **WebView** — HTML/CSS paywall renderer + preload pool | ✅ | ❌ |
| **Survey** — in-app surveys with branching logic | ✅ | ✅ |
| **Analytics** — events, autocapture, super properties, user properties | ✅ | ✅ |
| **Session Replay** — masked screen video with touches and checkpoints | ✅ | ✅ |
| **A/B Test & Feature Flags** — `BillDogABTestManager` | ✅ | ✅ |
| **Notifications** — push tokens, consent, deep links | ✅ | ✅ |
| **In-App Messages** — trigger-based modals and banners | ✅ | ✅ |
| **Virtual Currency** — server-synced wallet balances | ✅ | ❌ |

> **A/B Test & feature flags:** `BillDogABTestManager` is the single, canonical experiment / feature-flag surface, reachable through both `import BillDogFull` and `import BillDogEng` (`getVariant`, `allAssignments`, `getFeatureFlag`, `getFeatureFlagVariant`, `getFeatureFlagPayload`, `trackImpression`, `trackConversion`).
>
> A redundant paywall-facade shim — `confirmAllAssignments()` / `getExperimentOverrides()` / `forceExperimentVariant()` / `clearExperimentOverrides()` plus a duplicate paywall `getFeatureFlag` / `reloadFeatureFlags` cache — was **removed**. Use `BillDogABTestManager` for all experiments and feature flags.

---

## 📦 Installation

### Swift Package Manager

```swift
dependencies: [
    .package(url: "https://github.com/billdogai/billdog-ios-spm.git", from: "1.2.1-beta.2")
]
```

Then add **one** product to your target:

```swift
.target(name: "MyApp", dependencies: [
    .product(name: "BillDogFull", package: "billdog-ios-spm")   // or "BillDogEng"
])
```

In Xcode:

1. **File** → **Add Package Dependencies…**
2. Enter `https://github.com/billdogai/billdog-ios-spm.git`
3. Choose **Exact Version** `1.2.1-beta.2`.
4. Add **either** `BillDogFull` **or** `BillDogEng` to your app target.

The package has no dependencies of its own: Lottie is built into `BillDogFull`.

### CocoaPods

```ruby
pod 'BillDogFull', '1.2.0-beta.1'   # or 'BillDogEng'; the last version on CocoaPods
```

**CocoaPods trunk has been read-only since 2 December 2026**, so `1.2.0-beta.1` is the last BillDog version on CocoaPods. Later versions are on Swift Package Manager only: use SPM for a new project, and move a CocoaPods app to SPM to keep updating. React Native, Expo and Flutter apps are not affected: their pods download the SDK from the `billdog-ios-spm` releases themselves.

On CocoaPods, `configure()` registers neither analytics nor push. Without these lines after it, no event leaves the device:

```swift
BillDog.shared.use(module: BillDogAnalyticsManager())
BillDog.shared.use(module: BillDogNotificationsManager.shared)
```

---

## 🚀 Quick Start — `BillDogFull`

Configure once at launch, with your project's **public** key (`bd_public_test_…` or `bd_public_live_…`). The secret key is for your server only. `configure()` registers analytics, push and the cache for you, so `trackEvent` and the SDK's own paywall, purchase and app-lifecycle events are recorded. Register the other modules you use.

```swift
import SwiftUI
import BillDogFull

@main
struct MyApp: App {
    init() {
        BillDog.shared.configure(
            config: BillDogConfig(apiKey: "your_api_key", enableLogging: true)
        )

        // Only the ones you use
        BillDog.shared.use(module: BillDogInAppMessagesManager.shared)
        BillDog.shared.use(module: BillDogVirtualCurrencyManager.shared)
        BillDog.shared.use(module: BillDogWebViewManager.shared)
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```

### Identity & entitlements

```swift
// After your own sign-in. Purchases, access and analytics all follow this user.
// Use an id like user_<uuid>, the same one on every device.
Task {
    do {
        let result = try await BillDog.shared.logIn("user_3f2b8c1e-5d47-4a90-9b6e-2c7f10a8d934")
        print("Premium? \(result.customerInfo.hasEntitlement("premium"))")
    } catch {
        print("Login failed: \(error)")   // retry before you sell anything
    }
}

// Check access at any time (cached, refreshed for you).
Task {
    let customerInfo = try? await BillDog.shared.getCustomerInfo()
    if customerInfo?.hasEntitlement("premium") == true {
        // Unlock premium content
    }
}
```

```swift
// When the user signs out: the SDK continues as a new guest.
BillDog.shared.logOut()
// Also lock paid features in your own UI: offline, the SDK sends no update.
```

### Privacy controls

If your app must ask first, require consent before `configure()`, then pass on the user's own answer. Both are stored on the device.

```swift
BillDog.shared.setConsentRequired(true)        // before configure()
```

```swift
BillDog.shared.setConsentGiven(userAccepted)   // from your consent screen
```

That one answer covers analytics, session replay, surveys and messaging. `setConsent(for:granted:)` sets a single purpose, and `ConsentManager.shared.clearConsent(for:)` makes it follow the general answer again. Registering a push token needs the general answer: a `.messaging` yes alone is not enough. For push without tracking, set the purposes the user refused to `false`, then pass the general yes.

Analytics opt-out is per-module:

```swift
BillDog.shared.analytics?.optOut()   // the user opted out: stop collection
```

```swift
BillDog.shared.analytics?.optIn()    // the user opted back in
```

`optOut()` also stops session replay recording, not only its upload, however
it was started (the dashboard's switch, `BillDogConfig.sessionReplay` or
`BillDog.shared.replay`: they drive one recorder). Frames, touches and chunks are
discarded, not sent, including those already waiting in an upload queue: replay
frames queued or dead-lettered in analytics (whatever the dashboard's "Clear on
Opt-Out" says) and video chunks waiting to upload, even when the video recorder
was not set up in that launch. Only a request already on the wire is out of
reach. The opt-out is persisted, so the recorder does not start on a later launch
while the user stays opted out. `optIn()` resumes whatever the host had
switched on as a new recording, under a new session id, with sampling rolled
again. Nothing captured before the opt-out comes back.

---

## 🚀 Quick Start — `BillDogEng`

`BillDogEng` has no `BillDog` class. Its entry point is `BillDogEngSDK`: configure it once at launch, then register each module you use. A module you only create or configure yourself sends nothing.

```swift
import BillDogEng

/// The module instances your app keeps and calls.
enum Engagement {
    static let analytics = BillDogAnalyticsManager()
    static let abTest = BillDogABTestManager()
}

// Call it at launch
func startBillDog() {
    BillDogEngSDK.configure(config: BillDogConfig(apiKey: "your_api_key"))
    BillDogEngSDK.use(module: Engagement.analytics)
    BillDogEngSDK.use(module: Engagement.abTest)
    BillDogEngSDK.use(module: BillDogNotificationsManager.shared)
    BillDogEngSDK.use(module: BillDogInAppMessagesManager.shared)
}
```

Sign users in with `BillDogEngSDK.logIn(_:)` and out with `BillDogEngSDK.logOut()`. `logIn` alone does not create a new user in BillDog: copy `startSession` from the [iOS Eng guide](https://billdog.io/docs/ios-eng), which does. The guide also covers recording your StoreKit purchases.

Feature flags and experiments (available in both `BillDogFull` and `BillDogEng`). With `BillDogFull`, `BillDog.shared.abTest` is the manager — created on first use, evaluated for the SDK's current identity (no `setUserId` needed). It is not created at `configure()` because its fetch enrols the user in every running experiment.

```swift
let abTest = BillDog.shared.abTest     // BillDogFull; with BillDogEng, Engagement.abTest

// Wait for this launch's flags (default timeout 5 s). false: timed out or
// failed, and the getters answer from the previous launch's cache.
await abTest.waitForFlags()

if abTest.getFeatureFlag(key: "new_onboarding") {
    // flag is on
}

let variant = abTest.getFeatureFlagVariant(key: "checkout_copy")     // String?
let payload = abTest.getFeatureFlagPayload(key: "checkout_copy")     // Any?

let assignment = await abTest.getVariant(experimentId: "YOUR_EXPERIMENT_ID")
abTest.trackImpression(experimentId: "YOUR_EXPERIMENT_ID")   // when you show the variant
```

```swift
abTest.trackConversion(experimentId: "YOUR_EXPERIMENT_ID")   // when the user reaches the goal
```

---

## 🔌 Feature Reference

<details>
<summary>💳 Paywalls &amp; Billing — <code>BillDogFull</code> only</summary>
<br>

First connect the App Store and attach your products to an entitlement ([App Store setup](https://billdog.io/docs/app-store-setup)). Until then a customer can pay and get no access.

### Present a paywall (SwiftUI)

```swift
import SwiftUI
import BillDogFull

struct ContentView: View {
    var body: some View {
        Button("Show Premium") {
            Task {
                let shown = await BillDog.shared.presentPaywall(identifier: "premium_offer")
                if !shown {
                    print("Paywall not shown: check the connection and the identifier")
                }
            }
        }
    }
}
```

`presentPaywall` loads App Store prices, runs the Buy and Restore buttons and closes the paywall. A `PaywallView` you embed yourself buys and restores only when you pass no `onButtonPress`, and closing it is up to you. With `onButtonPress`, your code handles every tap: `"purchase"`, `"restore"`, `"close"`.

Inside your own `ScrollView`, pass `layout: .inline`: the paywall is as tall as its content and does not scroll by itself.

### Present a paywall (UIKit)

Every `PaywallPresentationHandler` callback is a closure property; all are optional.

```swift
BillDog.shared.presentPaywall(
    identifier: "premium_monthly",
    from: self,
    handler: PaywallPresentationHandler(
        willAppear: { paywallId in print("about to show \(paywallId)") },
        onPresent:  { paywallId in print("presented \(paywallId)") },
        onDismiss:  { paywallId in print("dismissed \(paywallId)") },
        onError:    { error in print("failed: \(error)") },
        onSkip:     { reason in print("skipped: \(reason)") },
        onPurchaseSuccess: { productId in
            .close   // or .keepOpen
        }
    )
)
```

### Purchases

`package` comes from an offering: `BillDog.shared.currentOffering?.packages`, after `getOfferings()`.

```swift
do {
    switch try await BillDog.shared.purchase(package: package) {   // or purchase(productId:)
    case .purchased, .restored:
        // Unlock from the entitlement, not from this result
        print("Premium: \(BillDog.shared.hasEntitlement("premium"))")
    case .cancelled:
        break
    case .pending:
        print("Waiting for approval")   // Ask to Buy: unlock nothing yet
    case .failed(let error):
        // The App Store charged, but BillDog refused to record it.
        // Show your support contact; don't offer to buy again.
        print("Contact support: \(error)")
    }
} catch {
    // Not proof that nothing was charged: ask the server before you offer to buy again
    let customerInfo = try? await BillDog.shared.getCustomerInfo(forceRefresh: true)
    print("Premium: \(customerInfo?.hasEntitlement("premium") == true)")
}
```

To apply an offer, pass parameters. Use one offer per purchase. If BillDog can't apply it, the purchase goes ahead at the standard price.

```swift
let params = PurchaseParams.Builder(productId: "pro_yearly")
    .with(promoOfferId: "promo_30off")   // or .with(winBackOfferId:), iOS 18+
    .build()

let result = try await BillDog.shared.purchase(params: params)   // handle it as above
```

Restore from a button only: it can show the App Store sign-in sheet. A restore is not proof of access, so check the entitlement after it.

```swift
_ = try await BillDog.shared.restorePurchases()
let customerInfo = try await BillDog.shared.getCustomerInfo()
print("Premium: \(customerInfo.hasEntitlement("premium"))")
```

### Web checkout

`purchaseViaWeb(productId:from:)` opens BillDog's web checkout and returns a
redemption token. It, a paywall's web checkout and a paywall's custom checkout
follow Apple's external purchase rules:

- **US storefront:** the checkout opens in the in-app sheet.
- **Other storefronts:** unavailable until you enrol in Apple's program, add the
  "StoreKit External Purchases or Offers" capability, and BillDog support turns
  on external purchase compliance for your app. With it on, the SDK shows
  Apple's notice first (declining it throws `WebCheckoutError.cancelled`) and
  the checkout opens in the default browser.
- **Unavailable:** nothing is created and `purchaseViaWeb` throws
  `WebCheckoutManager.ExternalPurchaseUnavailable` with a `reason`
  (`storefront_disabled`, `not_eligible`, …). Hide your web checkout button.
  A paywall reports a failed purchase.

`BillDogConfig(externalPurchases:)` is `.followDashboard` (the default, your
app's compliance setting) or `.off` (never run Apple's flow; web checkout then
opens only in the US storefront). Full guide:
[billdog.io/docs/web-checkout](https://billdog.io/docs/web-checkout#external-purchase-rules).

### Listening to SDK events

`BillDogEventBus.shared.subscribe(_:handler:)` delivers the SDK's own events
in-process (`BillDogEventBus.EventTypes`). Failure and restore events:

| Event | Carries |
| :--- | :--- |
| `purchase_failed` | `error`, `error_code` (the wire code: `STORE_ERROR`, `NETWORK_ERROR`, `REAUTH_REQUIRED`, …) |
| `restore_completed` | `restored_count`, `product_ids`, `items` |
| `restore_failed` | `error_code`, `message` (bus only; analytics does not record it) |
| `web_checkout_failed` | `reason` (`missing_redemption_token`, `no_app_user`, or the redemption's outcome). A cancelled checkout reports nothing. |

```swift
let id = BillDogEventBus.shared.subscribe(BillDogEventBus.EventTypes.restoreFailed) { event in
    print(event.properties["error_code"] ?? "")
}
BillDogEventBus.shared.unsubscribe(id)
```

A journey's custom action arrives as `BillDogEventBus.journeyCustomAction`
(`journey_custom_action`). `BillDogErrorCodes` and `BillDogEvents` hold every
error code and event name the SDK uses, so you don't have to type one.

### Your own purchase flow (a `PurchaseController`)

Every BillDog purchase entry point — paywall buttons, `purchase(productId:)`,
`purchase(package:)`, `purchase(params:)`, consumables — reaches your controller.
Your app runs StoreKit and **finishes its own transactions**; BillDog never does.
BillDog records the purchase from its App Store transaction, which the server
verifies with Apple.

```swift
BillDog.shared.configure(
    config: BillDogConfig(apiKey: "your_api_key"),
    purchaseController: MyPurchaseController()   // your PurchaseControllerProtocol class
)
```

Copy the complete controller from the [iOS guide](https://billdog.io/docs/ios) (Paywalls & Billing). If you write your own:

- Return `.purchased` only for a transaction StoreKit verified, with `StoreEvidence(verification)` as its evidence. A cancel is `.cancelled`, never `.failed`; Ask to Buy is `.pending`.
- In `purchase(request:)`, first refuse what `request.missingHardCapability(capabilities)` names (a quantity above 1, a win-back offer). Only the default implementation does this for you.
- In `restorePurchases()`, list what was restored. A paywall treats `.restored(items: [])` as "nothing to restore".
- Listen to `Transaction.updates` from launch and finish what it delivers (renewals, Ask to Buy approvals), unless RevenueCat or another library does.

Record a purchase you make outside a controller with
`try await BillDog.shared.recordPurchase(verification)`.

### Rendering tiers

| Tier | Renderer | Best for |
| :--- | :--- | :--- |
| **Native** | SwiftUI | Best performance; JSON-to-native conversion |
| **WebView** | HTML/CSS | Complex CSS-only effects |

The native renderer draws text, images, icons, buttons, stacks, packages, video, Lottie, tabs, toggles, checkboxes, segmented pickers, carousels and countdown timers, among others.

</details>

<details>
<summary>⚡ Offerings &amp; Caching — <code>BillDogFull</code> only</summary>
<br>

```swift
let offerings: [Offering] = try await BillDog.shared.fetchOfferings()
```

`fetchOfferings()` takes no arguments and answers from the local cache when it can. `BillDog.shared.currentOffering` is then the offering the server selected for this user, or `nil`. To build your own paywall UI from it, see [headless paywalls](https://billdog.io/docs/headless-paywalls).

`configure()` sets up the cache. Read its statistics after that:

```swift
let caching = BillDogCachingManager.shared
let stats = caching.getCacheStats()
print("paywalls: \(stats.paywallCount), surveys: \(stats.surveyCount)")
print("assets: \(stats.assetCount), bytes: \(stats.totalSizeBytes)")
print("renderer cached: \(stats.rendererCached) @ \(stats.rendererVersion ?? "—")")
```

Other cache controls: `clearPaywallCaches()`, `clearSurveyCaches()`, `clear()`, `getCachedPaywallAgeMs(identifier:)`.

</details>

<details>
<summary>📊 Product Analytics — both products</summary>
<br>

The analytics class is **`BillDogAnalyticsManager`**. With `BillDogFull` you can also use the facade shortcut:

```swift
BillDog.shared.trackEvent("song_played", properties: [
    "genre": "synthwave",
    "duration_seconds": 240
])
```

Everything else goes through the manager instance — with `BillDogFull`, the one `configure()` registered:

```swift
guard let analytics = BillDog.shared.analytics else { return }   // nil only before configure()

// Super properties — attached to every outgoing event
analytics.registerSuperProperties(["app_version": "1.4.2"])
analytics.registerSuperPropertiesOnce(["initial_referrer": "google"])
analytics.unregisterSuperProperty("initial_referrer")
analytics.clearSuperProperties()

// User properties
analytics.setUserProperties(["tier": "vip"])
analytics.incrementUserProperty("songs_count", by: 1.0)
analytics.unionUserProperty("favorite_genres", values: ["rock", "jazz"])

// The id events go out under
let distinctId = analytics.getDistinctId()

// Queue control
analytics.flush()
await analytics.flushAsync()

// Timed events — emits a "$duration" property (seconds)
analytics.timeEvent("level_completed")
// … later …
analytics.track(event: BillDogAnalyticsEvent(name: "level_completed", properties: ["level_number": 5]))
```

Sign users in with `BillDog.shared.logIn`, which identifies analytics too. With `BillDogFull`, don't call `analytics.identify`: purchases and access stay with the guest until the next launch. You don't need `alias`: it never moves purchases or access.

To use an instance of your own (a custom store directory, or your own `AnalyticsModuleInterface` pipeline), pass it to `BillDog.shared.use(module:)` at launch: registered before `configure()`, the SDK registers none; registered after, it replaces the SDK's, which stops recording and leaves its queued events to yours.

### Autocapture &amp; exceptions

All off by default.

```swift
analytics.enableSessionTracking()
analytics.enableScreenTracking()
analytics.enableAutocapture(AutocaptureConfig(enabled: true, maskAllText: true))
analytics.enableExceptionAutocapture()
```

`AutocaptureConfig(enabled:maskAllText:maskAllInputs:ignoreClasses:)` — `maskAllInputs` defaults to `true`.

### Plugins — intercept, modify, or drop events

```swift
final class DataMaskingPlugin: AnalyticsPlugin {
    func process(event: BillDogAnalyticsEvent) -> BillDogAnalyticsEvent? {
        if event.name == "debug_event" { return nil }        // drop

        var properties = event.properties
        if properties.keys.contains("email") {
            properties["email"] = "[REDACTED]"
        }
        return BillDogAnalyticsEvent(name: event.name, properties: properties, timestamp: event.timestamp)
    }
}

analytics.addPlugin(DataMaskingPlugin())
```

</details>

<details>
<summary>📹 Session Replay — both products</summary>
<br>

Masked screen video (H.264) with touches and checkpoints. Off by default. There is one recorder, and three ways to turn it on; however many you use, a session is recorded once:

* the dashboard's **Session Replay** switch, for a registered `BillDogReplayManager` (`BillDog.shared.use(module: BillDogReplayManager())`): its sample rate and masking (inputs masked, text not, unless the dashboard says so);
* `BillDogConfig.sessionReplay` with `enabled: true`: your own recording, and the dashboard's switch is then ignored;
* `BillDog.shared.replay.start()`: your own recording. Called while the dashboard's recording runs, it takes that recording over (with your options, if you `configure` them) rather than starting a second one, and the switch does not start or replace it afterwards.

With `BillDogFull`, the facade handle (its options mask everything by default):

```swift
var options = BillDogReplayOptions(projectId: "")   // the API key decides the project
options.triggerMode  = .session          // or .bufferUntilError
options.quality      = .medium
options.maskAllText  = true              // default
options.maskAllImages = true             // default

BillDog.shared.replay.configure(options)
BillDog.shared.replay.start()
```

Handle API: `start()`, `stop()`, `markCheckpoint(_:metadata:)`, `linkIdentity(distinctId:)`, `capture(reason:)`, `skipCurrentScreen()`, `maskView(_:)`, `unmaskView(_:)`, `optIntoCapture()`, `openLocalViewer()`.

With `BillDogEng`, register `BillDogReplayManager` (the dashboard's switch and `BillDogConfig.sessionReplay`), or drive the recorder directly through `SessionReplayManager.shared` (same API as the handle).

### Privacy masking

* UIKit: put `bd-mask` in a view's `accessibilityIdentifier`. The view and everything inside it are covered, however the recording started.
* SwiftUI: use `.billDogReplayMask()`.
* From code: `BillDog.shared.replay.maskView(mySensitiveView)`, or whole classes with `options.maskedClassNames`.
* Secure text fields are always covered. A recording the dashboard's switch starts does not mask text or images unless the dashboard says so: mark every private view.

</details>

<details>
<summary>💬 In-App Messages — both products</summary>
<br>

```swift
let messages = BillDogInAppMessagesManager.shared

// Evaluate and display messages matching a trigger
messages.checkForMessages(trigger: "checkout_abandoned", properties: ["cart_value": 49.99])

// Hold messages back while checkout is open
messages.paused = true
```

```swift
// Checkout closed
messages.paused = false
messages.showNextMessage()
```

</details>

<details>
<summary>📝 Surveys — both products</summary>
<br>

With `BillDogFull`:

```swift
if let presenter = BillDog.getSurveyPresenter() {
    presenter.present(
        surveyId: "YOUR_SURVEY_ID",   // the UUID in the dashboard URL: /dashboard/surveys/<id>/edit
        from: self,
        customerId: userId            // the id you passed to logIn; nil for a guest
    )
}
```

Full signature: `present(surveyId:from:handler:customerId:anonymousId:customVariables:interceptConfig:)` — everything after `from:` is optional. Leave `customerId` out with BillDog Auth. Pass a `SurveyPresentationHandler` for `onPresent` / `onDismiss` / `onComplete` / `onError` / `onNotPresented` / `onAnswerChanged`.

With `BillDogEng`, keep a presenter of your own:

```swift
let presenter = BillDogSurveyPresenter(
    surveyManager: BillDogSurveyManager(apiClient: BillDogRuntime.shared.apiClient)
)
```

</details>

<details>
<summary>🔔 Push Notifications — both products</summary>
<br>

Add the **Push Notifications** capability in Xcode and your APNs key in the dashboard ([Notifications](https://billdog.io/docs/notifications)). Then:

```swift
// 1. At launch, after configure: records opens and runs a push's tap action.
//    Skip it if your app has its own UNUserNotificationCenterDelegate (see the guide).
BillDogNotificationsManager.shared.foregroundHandler.install()

// 2. When you want to ask: shows the permission prompt, then asks Apple for the token
Task { await BillDogNotificationsManager.shared.pushSubscription.optIn() }

// 3. In your AppDelegate: register the token. Without this no push arrives.
func application(_ application: UIApplication,
                 didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Task {
        do {
            try await BillDog.shared.setDeviceToken(deviceToken)   // BillDogEng: BillDogEngSDK.setDeviceToken
        } catch {
            print("Push token not registered: \(error)")
        }
    }
}
```

`pushSubscription.optOut()` stops push for this device and keeps the token. `pushSubscription.updateToken(_:)` sends nothing to BillDog. If you [require consent](#privacy-controls), `setDeviceToken` throws until the user has given it.

</details>

<details>
<summary>🪙 Virtual Currency — <code>BillDogFull</code> only</summary>
<br>

The app reads balances. Your server grants and spends, with the secret key: `grantCurrency`, `addBalance` and the other write methods always throw in the app.

```swift
do {
    let balance = try await BillDogVirtualCurrencyManager.shared.getBalance(currencyId: "GEMS")
    print("Balance: \(balance)")
} catch {
    print("Balance unavailable: \(error)")
}
```

From your server:

```bash
curl -X POST https://api.billdog.io/v1/virtual-currency/transactions \
  -H "X-BillDog-API-Key: $BILLDOG_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "app_user_id": "user_3f2b8c1e-5d47-4a90-9b6e-2c7f10a8d934",
    "currency_id": "GEMS",
    "amount": 50,
    "type": "GRANT",
    "reason": "daily_reward",
    "idempotency_key": "daily_reward:2026-12-08:user_3f2b8c1e-5d47-4a90-9b6e-2c7f10a8d934"
  }'
```

Use one `idempotency_key` per grant and send the same key on a retry: the currency is granted once.

</details>

---

## 🔐 BillDog Auth

Sign-in, sessions and second factors, in the app. The refresh token is held in
the **Keychain**; the session token stays in memory and is refreshed for you.

`BillDogAuth` is in both products. Register it once, after configure:

```swift
BillDog.shared.use(module: BillDogAuth.shared)   // BillDogEng: BillDogEngSDK.use(module: BillDogAuth.shared)
```

A signed-in session already names the user, so don't call `logIn` as well. What happens to a guest's purchases: [BillDog Auth](https://billdog.io/docs/auth#guest-purchases).

### Signing in

`showHome`, `askForCode` and `showError` are your own functions.

```swift
import BillDogFull

// From your sign-in button
func signIn(email: String, password: String) async {
    do {
        _ = try await BillDogAuth.shared.attempt(
            identifier: email,
            strategy: .password,
            password: password
        )
        showHome()
    } catch BillDogAuth.AuthError.mfaRequired(let token, _) {
        askForCode(mfaToken: token)   // the password was right: ask for the second factor
    } catch {
        // .invalidCredentials is the same whether the identifier exists or not
        showError(error)
    }
}

// From your code screen. A wrong code spends mfaToken: start again at the password.
func submitSecondFactor(code: String, mfaToken: String) async {
    do {
        _ = try await BillDogAuth.shared.completeSecondFactor(code: code, mfaToken: mfaToken)
        showHome()
    } catch {
        showError(error)
    }
}
```

### Passwordless, and phone numbers

```swift
// "Send code" button. signUp sends a code only to a NEW user; a returning user
// gets one from requestCode.
try await BillDogAuth.shared.requestCode(identifier: "+14155550123", kind: "phone")
```

```swift
// Once the user has typed the code
let session = try await BillDogAuth.shared.attempt(
    identifier: "+14155550123",
    kind: "phone",              // REQUIRED — see below
    strategy: .smsCode,
    code: code
)
```

**`kind` selects the identity row and defaults to `"email"`.** A phone sign-in
that omits it looks up a phone number among email addresses and silently matches
nothing. Pass it on `requestCode`, `attempt` and `signUp` alike, and pass the
same value to all three.

### Restoring and ending a session

```swift
if let session = await BillDogAuth.shared.restore() {
    // signed in
} else if BillDogAuth.shared.hasStoredSession {
    // signed in, not renewed yet (offline, or before the first unlock):
    // stay in the signed-in experience; the SDK resumes the session itself
} else {
    // nobody is signed in
}
```

```swift
// From your "Sign out" button. Lock paid features in your own UI too.
await BillDogAuth.shared.signOut()   // scope: "this" (default) | "others" | "all"
```

Send `BillDogAuth.shared.authHeaders` with requests to your own API.

`restore()` returns `nil` rather than throwing. `nil` alone does not mean "not
signed in": an offline launch, or one before the device's first unlock after a
reboot, also returns `nil` while the session is intact, and the SDK renews it by
itself once the network is back or the Keychain unlocks. `hasStoredSession`
(no network) tells the two apart, as Auth0's `canRenew()` does: show a sign-in
screen only when it is `false`.

### Also available

All on `BillDogAuth.shared`:

- Organizations: `organizations()`, `createOrganization(name:)`, members, roles, invitations and domains.
- Passkeys (iOS 16+): `registerPasskey()` and `signInWithPasskey()`.
- Sign-up: `signUp` sends a code and signs nobody in; `attempt` with that code does. `config()` says whether the project needs a captcha or an invitation, which `signUp` takes as `captchaToken` and `invitationToken`.
- Passwords: `requestPasswordReset`, `resetPassword` and `changePassword`.
- `deleteAccount()`, which App Review requires of apps with sign-up. It needs a sign-in from the last 15 minutes, or it throws `BillDogError.reauthenticationRequired`: sign the user in again, then retry.

Samples: [iOS guide](https://billdog.io/docs/ios) and [BillDog Auth](https://billdog.io/docs/auth).

## Requirements

- **iOS 15.0+** — the published XCFrameworks ship device and simulator slices only; there is no macOS slice.
- **Xcode 27.2 or later** — the binaries are built with Swift 6.4.2. Older Xcode versions are not tested.

## Support

- 📖 [Documentation](https://billdog.io/docs)
- ✉️ support@billdog.io

## Documentation and resources

- [iOS SDK guide](https://billdog.io/docs/ios) — install, configure and ship the full SDK
- [iOS Eng SDK guide](https://billdog.io/docs/ios-eng) — analytics, flags, surveys and messaging without purchases
- [Quickstart](https://billdog.io/docs/quickstart)
- [App Store Connect setup](https://billdog.io/docs/app-store-setup) — shared secret, server notifications, StoreKit keys
- [Paywall builder](https://billdog.io/docs/paywall-builder) — design native paywalls without an app release
- [A/B experiments](https://billdog.io/docs/experiments) — test prices, paywalls and offers
- [Product analytics](https://billdog.io/docs/product-analytics)
- [Session replay](https://billdog.io/docs/session-replay)
- [BillDog Auth](https://billdog.io/docs/auth)
- [Migrating from RevenueCat](https://billdog.io/vs/revenuecat)
- [Support](https://billdog.io/support) — questions, bugs and feature requests

## Other BillDog SDKs

| Platform | Package | Docs |
|---|---|---|
| iOS (Swift) | [billdog-ios-spm](https://github.com/billdogai/billdog-ios-spm) | [iOS guide](https://billdog.io/docs/ios) |
| Android (Kotlin) | [billdog-android-full](https://github.com/billdogai/billdog-android-full) · [billdog-android-eng](https://github.com/billdogai/billdog-android-eng) | [Android guide](https://billdog.io/docs/android) |
| React Native · Flutter · Web | npm · pub.dev | [React Native](https://billdog.io/docs/react-native) · [Flutter](https://billdog.io/docs/flutter) · [Web](https://billdog.io/docs/web) |
| Superwall bridge (iOS) | [billdog-ios-superwall](https://github.com/billdogai/billdog-ios-superwall) | [Superwall integration](https://billdog.io/docs/superwall-integration) |
| Server (Go, PHP, Node, Python…) | [billdogeng-go](https://github.com/billdogai/billdogeng-go) · [billdogeng-php](https://github.com/billdogai/billdogeng-php) | [Server SDKs](https://billdog.io/docs/server-sdk) |
| AI coding agents (MCP) | [billdog-mcp](https://github.com/billdogai/billdog-mcp) | [MCP server](https://billdog.io/docs/mcp-server) |

Not sure which one you need? See [choosing an SDK](https://billdog.io/docs/sdk-selection).

## License

BillDog iOS SDK is available under the MIT license. See [LICENSE](LICENSE) for details.

---

Made with ❤️ by the BillDog team
