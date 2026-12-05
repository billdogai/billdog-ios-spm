# Changelog

All notable changes to the BillDog iOS SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added — `BillDogEventBus.isSubscribed(_:)`

- `BillDogEventBus.shared.isSubscribed(id)` is true while a subscription id is still registered (`clear()`, run by `BillDog.reset()`, removes every one), as on Android. The React Native, Expo, Flutter and Capacitor bridges use it to keep their bus subscriptions across configure instead of swapping them, which could lose an event sent while configure ran.

## [1.2.1-beta.1] - 2026-12-04

### Fixed — a purchase answered restored is not reported as a sale

- A purchase your `PurchaseController` answers `.restored` (the customer already owned it) is a restore, not a sale. Nothing was charged or recorded, so it no longer calls `onPurchaseCompleted`, puts `purchase_completed` on the event bus or records a `purchase_completed` analytics event. That event carried the product's price, so it was booked as revenue. It also no longer schedules a purchase reminder. The subscription status is refreshed, a paywall tap waiting on it hears success, and the paywall in front closes as a restore. `purchase` still returns `.restored`. This is what Android does.

### Fixed — `$identify` carries the traits again

- `BillDogAnalyticsManager.identify(userId:properties:)` (React Native and Flutter `BillDogAnalytics.identify`, an engagement-only app's sign-in) sent `$identify` without the properties when it signed the user in, since the analytics module started taking the SDK's one identity; they reached only `$user_update.$set`. `$identify` carries them again, as on Android, and `$user_update` is still sent once.

### Fixed — a web redemption refusal keeps the server's code

- A web purchase whose redemption the server refuses with a code it may retry (for example `RATE_LIMITED` or a payment not recorded yet) now keeps that code: `redeemAndNotify` ends in `RedemptionOutcome.error` with a `BillDogError` whose `serverAnswer` carries the server's code, status and details. The error's description is unchanged, and `WebCheckoutManager.WebCheckoutError` is unchanged.

### Fixed — store reads always return

- When StoreKit stalled while listing the device's transactions (seen under App Store throttling), `syncStorePurchases()`, restores, and the store reads at launch and on returning to the foreground could wait indefinitely, holding up whatever awaited them. Each read now takes at most 10 seconds and records what it read; the next one reads again.
- A restore that StoreKit cut short before anything was restored now fails with `storeUnavailable` (retry it) instead of reporting that there was nothing to restore. A paywall's restore button says so (try again) instead of "No Subscription Found".

### Fixed — the purchase-path bus events carry what the wrappers send today

Additive event properties on `BillDogEventBus` (no key is removed or renamed), the values Flutter's bridge built from the delegate, so a listener of the bus hears them for every purchase. They are for in-process listeners only: analytics does not record them and `BillDogDelegate.onAnalyticsEvent` does not receive them (`BillDogEventBus.busOnlyProperties`, one list), so both see every event with exactly the properties it had, and `restore_failed` is not recorded.

- `purchase_completed` carries `transaction_id` and `original_transaction_id` (StoreKit's `transactionID` / `originalID`; for `purchase(custom:)`, the ids the host's controller returned), each when there is one. `store_transaction_id` is unchanged.
- `purchase_failed` carries the failure's typed details next to `error_code`: `store_code`, `reason`, `retryable`, `proof`, `max_age_seconds`, `selector`, `placement_identifier`, `product_id` and (iOS only) `transaction_id`, each when the error holds it. `BillDogError.wireDetails` gives the same map for any error.
- `restore_completed` carries `items`, one `{product_id, transaction_id, original_transaction_id}` per restored purchase (a blank id left out). A restore that ends in `RestoreResult.failed` reports `restore_failed` (`BillDogEventBus.EventTypes.restoreFailed`) with `error_code` and `message`; it reported nothing.
- `subscription_status_changed` carries `entitlements` and `previous_entitlements`, the active entitlements after and before the change, as Flutter sends them (`identifier`, `isActive`, `willRenew`, `expiresAt`, …). `old_entitlements` / `new_entitlements` (the ids) are unchanged.
- `paywall_presented` and `paywall_dismissed` carry `identifier`, the identifier the app asked for (the value `onPaywallPresented` / `onPaywallDismissed` receive). `paywall_id` stays the wall's analytics id.
- `web_checkout_failed` carries `message`, the human sentence for the failure, and for a checkout link its `url` without the query or token (`scheme://host/first-path-component`).
- Observer mode (`observePurchaseStart`, `observePurchaseResult`, `observePurchaseError`) posts `purchase_started` / `purchase_completed` / `purchase_failed` on the bus as SDK facts marked `source: observed`, with `original_transaction_id` from the evidence and `error_code` on a failure. They reached the bus only as analytics' echo (`_analytics_echo`), which wrappers drop, so an app's own StoreKit purchase never reached them. Analytics records each once, from the bus, with the same properties as before (`transaction_id` and `order_id` included; `original_transaction_id` and `error_code` are not recorded for them), and the delegate's `onAnalyticsEvent` hears the same properties it did. React Native and Capacitor still send no purchase event for them: the app ran the purchase itself.

### Fixed — a floating-launcher survey's present is always answered

- `SurveyPresenter.present` with a `floating_launcher` survey answered nothing in two cases, so a caller waiting for the outcome (a React Native or Flutter `presentSurvey` promise) waited for ever. Each now reports the survey as not shown through `onNotPresented`, then `onDismiss`, as every other not-shown survey does: the survey's launcher is already on screen (`already_presenting`; a second launcher is no longer stacked on the first); the launcher leaves its window before it is tapped (`no_presenter`). A tapped launcher's survey reports its own outcome, as before. A tapped launcher whose survey fails to open shows again, as on Android, instead of staying hidden.

### Fixed — bus events say what the hybrid layer and analytics need

- `purchase_failed` on `BillDogEventBus` carries `error_code`, the failure's wire code (`STORE_ERROR`, `NETWORK_ERROR`, `REAUTH_REQUIRED`, …), next to `error`, for a store purchase and for `purchase(custom:)`. `BillDogError.wireCode` gives the same code for any error. iOS-only `receiptVerificationFailed` keeps the code Capacitor iOS reports today, `RECEIPT_VERIFICATION_FAILED`. Analytics records it with the event.
- `web_checkout_failed` (`BillDogEventBus.EventTypes.webCheckoutFailed`) reports every checkout link that did not end in a redeemed token, with `reason`: `missing_redemption_token`, `no_app_user`, or the redemption's outcome (`expired`, `already_redeemed`, `user_mismatch`, `invalid`, `refused` with `error_code`, `error`). iOS reported no web-checkout failure on the bus at all; Android did, for a link with no token only. A cancelled checkout is not a failure and reports nothing.
- `redeemAndNotify` (an app, or a wrapper finishing its own `purchaseViaWeb`) reports its outcome on the bus as well: `web_checkout_completed` on success, `web_checkout_failed` otherwise. A checkout link reports once, not twice.
- Analytics' echo of an app's own tracked event is marked `_analytics_echo` (`BillDogEventBus.analyticsEcho`) next to `_internal`, so a listener can tell it from the SDK's own notifications (`survey_completed` carries `_internal` too). The mark is never recorded.

### Fixed

- `onPurchaseFailed` reports a product the App Store does not sell as `BillDogError.productNotFoundError(productId:)` (as Android does), not `.configurationError`; `PurchaseError.asBillDogError(productId:)` maps it. Its message is the short `Product not found: <id>`; the advice the old message carried (check the App Store id, App Store Connect, the Sandbox account, `simulatedPurchases`), and why a monthly commitment plan is unavailable, are logged as a warning when the purchase fails, as RevenueCat logs configuration hints beside a typed error.
- A paywall embedded in one of the app's own screens (`getPaywall`, then `addChild`) inside a navigation stack is no longer treated as pushed: its Close button no longer pops the app's screen, it is never adopted as the presented paywall (which refused `register` with `PAYWALL_ALREADY_PRESENTED` while it was on screen), and it ends its wall when it is removed from that screen.

### Added — `BillDogHybrid` on billdog-ios-spm

- The React Native, Expo and Flutter wrappers' iOS bridge layer, compiled (native-sdks/ios-hybrid), as a third product of the release next to `BillDogFull` and `BillDogEng`. For the wrappers' pods and SwiftPM plugin; not for native apps. `BillDogFull` and `BillDogEng` do not change.
### Fixed — App Store Connect no longer rejects apps for a missing calendar purpose string

- `BillDogCore` imported EventKit for `CalendarManager`, so every app linking `BillDogFull` or `BillDogEng` linked EventKit, and App Store Connect rejected the upload (ITMS-90683, missing `NSCalendarsUsageDescription`) even when the app never used the calendar. The calendar API now reaches EventKit through the Objective-C runtime (the approach Superwall uses for its Contacts, Location and Microphone permissions), so the SDK binary no longer links it. The public API is unchanged.
- To use `requestCalendarPermission()` / `addCalendarEvent(event:)`, link `EventKit.framework` in the app target and add `NSCalendarsUsageDescription` and `NSCalendarsFullAccessUsageDescription`. Without EventKit, `isCalendarSupported` is false; without the purpose string, the SDK logs an error and returns not granted instead of asking (which would crash).

### Fixed

- A web checkout bought from a BillDog paywall is redeemed. The paywall's web-checkout button was handed the redemption token when the return link arrived, and dropped it: the customer paid and nothing was granted until the token expired. The paywall's checkout is now redeemed by the link handler (`handleDeepLink` / `completeWebCheckout`), which reports it (`web_checkout_completed`, the customer info refresh), as on Android. `purchaseViaWeb`'s own callers are still handed the token they redeem. New: `WebCheckoutManager.handsReturnLinkToCaller(_:)` says whether a return link goes to the waiting caller, for bridges that report return links themselves.
- `purchaseViaWeb` waits while the customer is paying. It threw a 60-second timeout (`NETWORK_ERROR`) while the checkout sheet was still open, entering a card or passing 3-D Secure. Swiping the sheet away now ends it as a cancel, as the Done button does; a 30-minute ceiling only guards a sheet that closed without a callback.

### Fixed — `refreshSubscriptionStatus()` reads the server

- `refreshSubscriptionStatus()` read customer info with the default `.cachedOrFetched`, which returns a cache younger than five minutes as is. A refresh right after a logIn, a restore, a custom (`PurchaseController`) or host purchase could therefore publish the status the SDK already held, and a new entitlement appeared only once the cache went stale. It now reads the server (`.fetchCurrent`), as Android's `refreshSubscriptionStatus` does. A failed read still keeps the last-known status, and an answer for a user who is no longer current still publishes nothing.

### Fixed — Apple's external purchase flow: a stuck notice, kept tokens

These fix the external purchase flow added below; it hasn't been released yet.

- **A notice that never answers no longer hangs the caller.** If Apple's notice stays unanswered for 5 minutes, the checkout ends as `WebCheckoutError.cancelled` (`purchaseViaWeb` throws it), and the next tap starts over.
- **Kept tokens don't slow a tap.** Tokens kept from an earlier failure are now sent in the background. Before, a tap waited for them first.
- **A refused kept token no longer holds up the rest.** If BillDog refuses one kept entry for this caller (no proof, an expired proof, another customer's), it's kept for a later try, and the entries after it are still sent.
- **Kept tokens go to the customer they were issued to,** not to whoever is signed in when they're sent.
- **Concurrent writes to the kept tokens no longer lose entries.**
- **One `sdk-config` request at launch.** Launch tokens now wait up to 10 s for the SDK's own `sdk-config` answer, instead of fetching it a second time.
- **No second notice over one still on screen.** When Apple's notice times out, its sheet may still be up. Until it answers, a new tap shows no other notice and fails as unavailable (`notice_pending`), not as a decline. Both cases are logged.
- **Kept tokens BillDog can never accept stop being sent.** An entry refused with a proof error that no retry changes (`unsupported`, `wrong_environment`) is now dropped once it has been refused in 3 launches, and logged. Many tries in one launch count once, so signing in again still has time to fix a stale session. Before, it was sent on every tap and launch for 30 days.
- **No 10 s wait against an older server.** Any `sdk-config` answer now counts as this launch's, including one without the external purchase block.
- **The notice's 5-minute timer is cancelled** once the notice answers.

### Added — Apple's external purchase flow for web checkout (EU), and the storefront policy

Web checkout and a paywall's custom checkout now follow where Apple allows a link out to a web purchase. The dashboard sets this per project, `create-web-checkout` enforces the same rules, and StoreKit decides eligibility at runtime. No storefront list is built into the SDK.

- **Where no program is needed (the US by default):** nothing changes. Your `presentExternalPurchaseDisclosure(continueWith:cancel:)` is asked, then the checkout opens in the in-app sheet.
- **Where Apple's program applies (EU), with the dashboard's External purchase compliance on:**
  - The SDK checks `AppStore.canMakePayments` and `ExternalPurchaseCustomLink.isEligible`.
  - It shows Apple's notice: `showNotice(for: .outOfApp(destinationURL:))` on iOS 27.2+, `showNotice(type: .browser)` on 18.1–27.1.
  - It reads Apple's tokens (ACQUISITION and SERVICES in the EU, LINK_OUT where that applies) and sends them with the checkout, so BillDog can report them to Apple.
  - The checkout then opens in the **default browser**, as Apple's notice says it will.
  - **How long it's waited for:** the 60 s `purchaseViaWeb` bound applies only to the in-app sheet. A browser checkout takes as long as the person takes. It ends on its return link. If the person comes back to the app without the link, it ends as `.cancelled`, not a failure, and its redemption token is kept so a payment completed after all still redeems.
  - **Apple's tokens are never dropped.** If the checkout fails after Apple issued them, the tokens are recorded with BillDog on their own. That covers a refusal, an unknown product or an outage. If that fails too, they're kept on the device across launches and sent at the next launch or checkout. The same applies to a custom checkout's tokens and to launch tokens.
  - Your disclosure delegate isn't asked there too, so nobody is prompted twice. Declining Apple's notice cancels the checkout: `WebCheckoutError.cancelled`, and the paywall reports a cancelled purchase.
  - This needs the "StoreKit External Purchases or Offers" capability (`com.apple.developer.storekit.custom-purchase-link.allowed-regions`) on your app. Without it StoreKit says the app isn't eligible, and the SDK logs that once.
- **Anywhere else:** web checkout is unavailable and nothing is created. `purchaseViaWeb` throws the new `WebCheckoutManager.ExternalPurchaseUnavailable` (with a `reason`). `createAndOpenCheckout` completes with `.serverError`, as the server's region refusal always did. A paywall reports a failed purchase. It's a separate error type, not a new `WebCheckoutError` case, so code that switches over `WebCheckoutError` keeps compiling.
- **A paywall's custom checkout follows the same rules.** Under Apple's program its tokens are recorded with BillDog, and their ids are appended to your URL as `bd_external_purchase_token_id`.
- **Launch tokens (EU):** Apple asks apps to request ACQUISITION and SERVICES when the app launches. The SDK does this at configure and on `logIn`, only where the storefront policy says Apple's program applies and StoreKit says the app is eligible, and records them with BillDog. It never requests a LINK_OUT token at launch; those are requested per purchase. There's no notice at launch.
- **New `BillDogConfig.externalPurchases`.** `.followDashboard` (the default) or `.off`. Off, the app never runs Apple's flow: web checkout opens only where no program is needed.
- **The policy reaches the SDK in `sdk-config`** (`web_checkout.external_purchase`) and is kept across launches. Unless the SDK's own `sdk-config` fetch already brought it, it's fetched once per launch before the first decision; concurrent taps share that one fetch. Without any policy, the server's default applies: the US only.

### Fixed — a paywall's purchase tap is answered only by the purchase of its product

- BillDog's purchase path reports every store purchase's end to the paywall tap waiting on it, and it answered every waiting purchase tap, whatever was bought. A purchase the app started for another product could end a paywall's tap (closing it, or running its onComplete) while that paywall's own purchase was still in progress. A paywall's purchase tap now names its product (`PaywallActionOutcomes.awaitPurchaseOf`), and only the purchase of that product answers it. A tap with no product named hears any purchase, as before. Android has the same rule.
- **A custom product's purchase now ends the paywall tap waiting on it.** A product sold through the app's `PurchaseController` (Stripe, Paddle, in-house) reported only a thrown purchase to the tap. A purchase, cancel, pending or failure it returned left [Purchase, Close] waiting out its timeout, on a presented paywall and an inline one. It now reports its end as a store purchase does: purchased → success, cancelled or pending → cancelled, failed or thrown → failed. That holds whether it was bought through `purchase(custom:)` or a tap or `purchase(productId:)` that names it. Android has the same fix.

### Fixed — declining Apple's external purchase disclosure cancels the checkout at once

- **New `BillDogDelegate.presentExternalPurchaseDisclosure(continueWith:cancel:)`.** Call `continueWith()` when the user accepts Apple's disclosure, or `cancel()` when they decline. Only the first call counts. Its default calls the existing `presentExternalPurchaseDisclosure(continueWith:)`, so an app that implements only that one behaves exactly as before.
- Before, the disclosure had no way to say no. If the user declined, the web checkout's completion was never called. `purchaseViaWeb` waited out its 60 s timeout and threw a timeout error, so the paywall reported a failed purchase for a user who had just said no. Meanwhile the waiting checkout was handed any checkout link that arrived.
- Now a decline ends the checkout at once with `WebCheckoutError.cancelled`, and the paywall reports the purchase as cancelled, the same as closing the checkout sheet. Its redemption token is dropped, since nothing was opened.
- **A second web checkout no longer silently drops one that is still waiting.** The first one's caller hears `.cancelled` instead of timing out. A disclosure answered late can't end a newer checkout: a late decline is ignored, and a late continue opens nothing.
- **A paywall's web-checkout tap reports a cancelled checkout as cancelled**, whether the user declined the disclosure or closed the checkout sheet. Both paywall paths reported every web-checkout error as a failed purchase.
- **A paywall's custom checkout (`custom_checkout`) asks for the same disclosure before opening its URL.** It used to open the external purchase URL without asking. A decline opens nothing and reports the purchase as cancelled. `autoDismissPaywall` now closes the paywall only once the URL opened, never under the disclosure or after a no.

### Fixed — `Package.introductoryOffer` carries the intro's cycles

- `numberOfPeriods` is StoreKit's `periodCount`, and several cycles are `.payAsYouGo` (one is `.payUpFront`). It said 1 period and pay-up-front for every intro, so a pay-as-you-go "$1.99/month for 3 months" read as one month. Android has the same fix.

### Added — products carry their free trial and intro price; analytics autocapture can be turned off

- **`fetchProducts` returns each product's free trial and introductory price.** `Product` has two new fields, `freeTrialPeriod: SubscriptionPeriod?` and `introductoryPrice: IntroductoryPrice?` (price, priceString, period, cycles). They are read from StoreKit 2's `subscription.introductoryOffer` and have the same names, shape and trial/intro split as Android's `StoreProduct` (`toIsoDuration()` gives the ISO period, e.g. `P1W`). Before, `Product` had neither, so every wrapper's `getProducts` on iOS returned products with no trial or intro.
  - **On iOS these are the offer configured in App Store Connect, NOT filtered by this customer's eligibility.** StoreKit reports the introductory offer whether or not this Apple Account can still redeem it (it redeemed one in the subscription group before). Play, by contrast, lists only offers the user is eligible for. Call `BillDog.shared.checkTrialOrIntroEligibility(productIds:)` before showing or promising a trial or intro price. RevenueCat works the same way: its iOS `StoreProduct.introductoryDiscount` is not eligibility-filtered either, and is paired with `checkTrialOrIntroDiscountEligibility`.
- **New `disableAutocapture()` and `disableExceptionAutocapture()` on the analytics module**, as Android has. They switch element autocapture and uncaught-exception autocapture off at run time. `disableExceptionAutocapture()` puts back the exception and signal handlers that were installed before BillDog's. `enableAutocapture(_:)` / `enableExceptionAutocapture()` turn them back on. Before, once autocapture was on (by config, dashboard or call), only `optOut()` or a reset stopped it.

### Fixed — a free trial is no longer also a $0 intro price; `enableAutocapture` always turns autocapture on

- **A product's free trial and its introductory price are separate, as on Android.** A free trial used to fill a package's `StoreProduct.introductoryPrice` too, at price 0. So on iOS alone, a product with a free trial also read as having a $0 intro offer. Now a free trial fills only `freeTrialPeriod` (the whole trial), and a paid intro fills only `introductoryPrice`. Pay-as-you-go is the price per `period` for `cycles` periods; pay-up-front is one price for the whole `period`. The offerings' packages and the monthly commitment plan's own intro use the one split (`StoreProduct.introPricing`). **Visible change on a paywall:** for a product with a free trial, `product.introPrice` is now empty, `product.hasIntroOffer` is false, `discount-percent` no longer reads "100%", and `Package.hasIntroductoryOffer` / `introductoryOffer` no longer report a $0 intro. The trial shows only through the free-trial variables (`product.hasFreeTrial`, `product.trialPeriod`, `product.trialPeriodText`, `offer.type` = `free_trial`), as on Android. The best-offer ranker no longer counts a trial as a $0 intro price either.
- **`enableAutocapture(_:)` turns element autocapture on whatever the config's `enabled` says.** The call itself is the switch, as on Android, and the config's masking options are kept. Before, a config with `enabled: false` installed a tracker that never observed a tap.

### Fixed — a paywall's post-purchase actions run, and its custom action reaches the app

- **A paywall's post-purchase actions now run on iOS.** The server keeps them per device configuration (`configurations.<category>.postPurchaseActions`), and the SDK looked for them at the top level of the paywall, where they never are. So after a purchase the paywall always closed at once, and none of its post-purchase actions ran. They are now read from the device configuration the paywall shows, the same one its layout comes from. Android already read them from there. **Behaviour change:** a paywall whose post-purchase behaviour is `none`, or `custom` with no `close` action (and no `delayBeforeClose`), now stays open after a purchase. Before this fix it always closed. This matches Android. If such a paywall should close after a purchase, add a `close` action or set the behaviour to `close`.
- **A post-purchase custom action reaches the app.** It now reaches the app the way a button's custom action does: `BillDogDelegate.handleCustomPaywallAction` and the `paywall_custom_action` event, which the React Native, Flutter and Capacitor bridges listen to. The event carries `source: "post_purchase"` and the paywall's id. Before, it was only sent as an analytics event named after the action, which no app could hear. That analytics event is still sent. Android has the same fix.

### Fixed — the host's `dismiss()` keeps a purchase that has already landed

- If the app called `BillDog.dismiss()` while a paywall's host was still deciding about a purchase, the walls underneath a "Show Another Paywall" wall closed as `.dismissed` instead of as the purchase. Their host's `onDismiss` and the close reason said dismissed, though the purchase had been made in their chain. A purchase or restore that has landed on a paywall is now what it closes as, whoever closes it, as on Android.

### Fixed — a paywall underneath honours its host's later answer after the wall on top closes

- In a "Show Another Paywall" chain, a purchase on the wall on top also asks the wall underneath's host. If that host answered later (`onPurchaseSuccessDeferred`) and the user closed the wall on top meanwhile, the wall underneath was put back with no close result and the answer that came afterwards was never applied, so the buyer stayed on it even when its host answered `.close`. The answer now applies when it comes: `.close` closes it (as the purchase), `.keepOpen` keeps it. If the wall underneath has meanwhile opened another wall, it closes once that wall closes. It is no longer closed by dismissing what it presents, which closed the new wall instead and lost the close. Android has the same fix.

- **Every wall in the chain is asked, whatever the user closes.** With walls G → A → B, a purchase on B asks A's host and then G's, nearest first, once B's own host has answered, and each closes on CLOSE / `.close`. Closing B, or A, while a host decides no longer drops the questions above it.
- **A wall underneath closes as the purchase.** Each wall the purchase converts closes as the purchase from the moment it is made. That holds even if the user closes it before its host answers. Its host's KEEP_OPEN / `.keepOpen` still keeps it open.
- **The wall it was bought on does not wait.** Its post-purchase actions follow its own host's answer alone, and no longer wait for the hosts of the walls it was opened from. Both platforms now behave this way.

### Fixed — `fetchProducts` reports a store failure as a typed error, as Android does

- `BillDog.shared.fetchProducts(productIds:)` throws `BillDogError.storeUnavailable` when the App Store could not answer (no network, StoreKit's system error, not available in this storefront) and `BillDogError.storeError` with StoreKit's code for any other store failure, the kinds Android's `getProducts` throws. It rethrew StoreKit's raw error, so the React Native, Flutter and Capacitor wrappers reported `UNKNOWN_ERROR` on iOS where Android gave `STORE_UNAVAILABLE` / `STORE_ERROR`, and an app could not tell the store being down from anything else. Ids the App Store does not list are still simply absent; an empty result means no products. The win-back offer lookups (`eligibleWinBackOffers`, `WinBackOfferManager.eligibleOffers`, whose doc already promised `storeError`) throw the same way. Purchases keep their own error mapping, and offerings still load with backend products when the store fails. A cancelled task (a SwiftUI `.task` whose view went away) still throws `CancellationError`, not a store error.

### Fixed — placement on presented paywalls, `purchase(custom:)` errors

- **A paywall shown by `register(placement:)` names its placement.** `PaywallInfo.placementId` now carries the placement's server id (the id a purchase on it carries as `presented_placement_id`), and the new `PaywallInfo.placementIdentifier` carries the identifier the app passed to `register` (Superwall's placement name). Both are set in `willPresentPaywall`, `didPresentPaywall` and `didDismissPaywall`. The `paywall_presented` and `paywall_dismissed` events carry them as `placement_id` (the server id only, as the SDK's headless events already do) and `placement_identifier`. This covers walls from `register` and from inline placement configuration (`registerWithConfig`). The server id is included only when the SDK knows it. The rule is the join with purchases: an impression carries the placement a purchase from the same wall carries as `presented_placement_id`. A paywall presented directly, or embedded (`PaywallView` / `PaywallScreen`), that renders an offering a placement returned carries that placement's server id as `placement_id` (no identifier: the app named none). One with no placement anywhere carries neither. Android's embedded `PaywallScreen` impression now carries it too, as iOS's did. `PaywallInfo.placementId` used to always be empty.
- **A paywall's impressions and its purchases always name the same placement.** A wall's placement is decided once, when it is shown. It is the placement the app named, if the server answered it (its id is known); otherwise it is the placement the offering it renders came from. A purchase made on the wall (by product id, which is how a paywall buys) carries that value as `presented_placement_id`, and every impression of the wall carries it as `placement_id`: `paywall_presented`, `paywall_dismissed` and `PaywallInfo.placementId`. On iOS that includes a paywall the host presents (`getPaywall(forPlacement:)`, which now names its placement, and the SwiftUI `.paywall` presenter), which used to send no placement on its impression while its purchases carried the offering's. A purchase from a wall shown by inline placement configuration with a known placement id used to carry the offering's placement while its impression named the configured one. A named placement whose id is not known no longer pairs its identifier with the offering's placement id. For a host-drawn paywall (`trackPaywallPresented`), the impression now carries the placement its offering came from; before, it carried none unless the app passed one. If the offering came from no placement, the impression carries the id of the placement the app passed, when that id is known. Until `trackPaywallDismissed`, and while no BillDog paywall is on screen, a purchase by product id is resolved within that offering and carries exactly the placement the impression decided. It used to resolve the current offering's package first, which carries no placement. A purchase of a `Package` carries that package's own placement, as before.
- **`purchase(custom:)` says why it cannot run.** Before `configure` it throws `configurationError` "BillDog SDK is not configured — call BillDog.configure(...) first". With the SDK's own StoreKit controller it throws "purchase(custom:) requires a host-supplied PurchaseController — …". Android uses the same messages. Both cases used to say "Invalid SDK configuration. Check your API key and project URL."

### Fixed — a host can answer `onPurchaseSuccess` later, so a wrapper can keep the paywall open

- New `PaywallPresentationHandler.onPurchaseSuccessDeferred: ((productId, decide) -> Void)?`. It is called on the main thread when a purchase completes; the host calls `decide(.close | .keepOpen)` once, from any thread. The SDK awaits the answer without blocking the main thread, then takes exactly the path a synchronous answer takes: `.close` runs the paywall's post-purchase actions (or the tapped Purchase's onComplete actions) and closes it as a purchase; `.keepOpen` keeps it open. With no answer within `PaywallPresentationHandler.purchaseAnswerTimeout` (10 s) it counts as `.close`, the default, and a late or second answer is ignored. When set, it is used instead of `onPurchaseSuccess`, which keeps working as before (answered at once, on the purchase's own thread).
- Why: `onPurchaseSuccess` must answer on the spot, so a host whose answer comes through the main thread (Flutter, Capacitor's bridge) could not keep a paywall open. A wrapper that answered `.keepOpen` and dismissed the paywall afterwards skipped the post-purchase actions and closed as `programmatic`. This is the small piece that fixes that path, not a new feature.
- A placement's handler asks the host in the host's own form (a synchronous `onPurchaseSuccess` still on the purchase's thread, where the React Native and Flutter bridges can wait), and the walls underneath a "Show Another Paywall" wall are asked too.
- The wall a purchase was made on is captured, and the purchase recorded on it, before the host is asked. A wall the user closes while the host decides closes as the purchase (`purchaseCompleted`), and nothing runs on it, or on the wall that comes back to the front, afterwards.

### Fixed — one event per real change: push subscription and identity status

- Push-subscription observers (`PushSubscriptionObserver`, and the React Native, Flutter and Capacitor `pushSubscription` events that forward it) hear each change of the subscription state once, and nothing when it did not change, as OneSignal's push-subscription observer fires. An opt-out told them twice with the same state (at once, and again after the server step), and the APNs callback after an opt-in (`updateToken` with the token the install already had) told them again. A repeated opt-out or opt-in, the same token or the same subscription id is no longer reported as a change. Every step still publishes the state, so an opt-in racing an opt-out still ends on the right state; only a state different from the last one told is delivered (`publishSubscriptionState`). Observers are now called on the main thread, one change at a time, each with the state as it is then, so a change made on another thread can no longer reach them after a newer one.
- An identity change announces the new user's subscription status once. `logIn`, `logOut` and `switchUser` announced `.unknown` and then the real status (two `onSubscriptionStatusChanged`, `subscription_status_changed` events and bus events per change). The new user's status is now announced when it is known, from their saved answer or the read that follows, as the change from the status the app last heard; it is announced as `.unknown` only when that read brings no answer (offline, refused). `subscriptionStatus` and `customerInfo` still show `.unknown` / nil from the moment of the switch until then, never the previous user's. RevenueCat calls back once with the new user's CustomerInfo. Android has the same fix.

### Fixed — a read no longer publishes its answer over a newer one

- `logIn`, `switchUser`, the guest's read after `logOut`, `refreshSubscriptionStatus` and `refreshEntitlementsIfStale` published the customer info they read after the customer-info stream had already published the SDK's latest. When another read applied a newer answer in between, `subscriptionStatus` and `customerInfo` went back to the older answer, and a status change could be announced twice (forward and back). They now publish what the SDK holds (`publishLoadedCustomerInfo`), as the stream does. Android has the same fix.

### Fixed — found by the React Native method-parity audit (2026-11-28)

- `BillDogAnalytics.identify(userId:properties:)` sends `properties` as the person's (`$user_update` `$set`) every time. When the SDK was already acting as `userId` (after `BillDog.logIn`, or a second identify), they rode on the `$identify` event only, and only `$user_update` writes person properties, so they never reached the profile. Android had the same gap on every call (fixed in the Android SDK).
- `BillDogInAppMessagesManager.showNextMessage()` shows the next message on the main thread and only when none is on screen, as a triggered message is shown and as Android does. It presented from the caller's thread (the React Native and Flutter bridges call it from their own queue) and could stack a second message over a visible one.
- `Product.isoSubscriptionPeriod` carries the period as ISO 8601 (`P1M`, `P3M`, `P1Y`) next to the display label `subscriptionPeriod` (`"monthly"`). The React Native, Flutter and Capacitor `getProducts` document and send ISO, as Android's `Product.subscriptionPeriod.toIso8601()` does; on iOS they only had the label, so a monthly product read `"monthly"` on iOS and `"P1M"` on Android.

### Fixed — `SubscriptionPeriod.fromIso8601` reads the backend's hyphenated durations

- `"2-month"`, `"3-month"` and `"6-month"` (admitted values of `products.subscription_duration`) parse as `P2M` / `P3M` / `P6M`. The loose form needed a space or nothing between the number and the unit, so they read as no period, and a backend product carrying one had no period at all. The other admitted values (`weekly`, `monthly`, `quarterly`, `yearly`, `lifetime`) already parsed. The wrappers (Flutter) use this parser for every period they pass on.

### Fixed — `onProductSelectionChange` keeps observing after a paywall opens or closes

- `BillDog.shared.onProductSelectionChange(componentId:callback:)` subscribed through the paywall store's per-wall subscriptions, which every paywall's start (with none on screen) and end drop. An app that subscribed and then showed a paywall heard nothing, and no paywall after the first could be observed. The React Native, Flutter and Capacitor selection streams all sit on this call.
- The observer now belongs to the app: `ProductSelectionBridge` keeps it outside any paywall's state, and the store tells it of every write to `element:<componentId>.selectedIndex` (the paywall's initial selection, a tap, `setSelectedProductIndex`), on the main queue. It hears every paywall shown after it is added, a paywall opened on top included, and survives `clearCache()` and `reset()` (it holds no user's data, and the wrappers keep one per component). Only the returned closure removes it, and only it; calling it twice does nothing. The renderer's own subscriptions keep their paywall scope.
- An observer is no longer called at once with the current selection when it is added; it hears changes, as on Android. Read the current one with `getSelectedProductIndex(componentId:)`.
- A renderer subscription's unsubscribe removed the key's last subscription, whoever's it was; it now removes its own.
- `ProductSelectionBridge.registerExternalStateManager` no longer takes `subscriber:`; only the SDK's paywall store calls it.

### Fixed — closing the offer-code redemption sheet is not an error

- `presentCodeRedemptionSheet()` returns when the customer closes the App Store's offer-code sheet. StoreKit 2 throws `StoreKitError.userCancelled` for it (iOS 27), which the SDK passed on, so a wrapper that reports the error (React Native) showed a failed call. Any other StoreKit failure still throws. RevenueCat's call has no outcome either: a redeemed code arrives as a transaction.

### Fixed — a paywall's custom actions and links reach every listener, once

- A paywall's custom action, link and deep link now also go on `BillDogEventBus`, with the same timing as `BillDogDelegate`'s `handleCustomPaywallAction`, `paywallWillOpenURL` and `paywallWillOpenDeepLink`. The new event types are `EventTypes.paywallCustomAction` (`paywall_custom_action`, properties `name` and `paywall_id`), `EventTypes.paywallWillOpenURL` (`paywall_will_open_url`, `url` and `paywall_id`) and `EventTypes.paywallWillOpenDeepLink` (`paywall_will_open_deep_link`, `url` and `paywall_id`). These events are how the React Native, Expo and Capacitor wrappers hear them: those wrappers don't own the native delegate. A dashboard button with a custom action did nothing a hybrid app could see.
- `paywall_id` is the tapped paywall's own id. It is left out when the paywall isn't known; it is never the last presented paywall's.
- A link on a natively drawn paywall reached `paywallWillOpenURL` twice. It now arrives once.
- All three are fire-and-forget, as with Superwall: the paywall opens the link itself, and a custom action leaves the paywall as it is.
- These are notifications for the host, not analytics. The analytics module doesn't record them (`EventTypes.notRecordedByAnalytics`).
- `ActionHandler.paywallId` (default `nil`) names the paywall a handler belongs to. `CallbackActionHandler(onButtonPress:legalUrls:paywallId:)` takes it.

### Fixed — a boolean survey `answer_number` is not a number

- `SurveyAnswer.fromBridgeDictionary` (the WebView, React Native and Flutter survey bridges) read a boolean `answer_number` as 1 or 0, because a JS/Dart boolean arrives as a CFBoolean `NSNumber`. It now leaves a boolean out, as Android does. Real numbers, 0 and 1 included, are unchanged. No BillDog survey sends one: boolean questions answer in `answer_text`.

### Fixed — one session-replay recorder: the dashboard switch and `replay.start()` no longer record a session twice

- The SDK had two replay recorders. The dashboard's Session Replay switch started a screenshot recorder (`BillDogReplayManager`) that sent JPEG frames as `$snapshot` analytics events, filed under the analytics session id; `BillDog.shared.replay.start()` started the video recorder, which uploads under its own token. A host that did both (the React Native bridge registers the module and starts the video recorder from `start()`) got two recordings of every session, and replay is billed per recording. Reproduced on an iPhone 15 Plus: switch on, then `replay.start()`, gave a `$snapshot` stream under analytics session `sess_b04e76b1…` and a video recording under `sess_B22E9DC2…`.
- Now there is one recorder, the video one, and it moved from `BillDogPaywall` into the `BillDogReplay` module, so the engagement-only `BillDogEng` product records video too. `BillDogReplayManager` is the module the dashboard's switch reaches it through, and `BillDogConfig.sessionReplay` starts it as well. Android's rules apply (`hostOwnsReplay`): the switch never replaces or restarts a recording the host configured, started or stopped; a host `configure`/`start` while the switch's recording runs takes that recording over (its open chunk ships under the old options) instead of adding one. The screenshot recorder and its `$snapshot` path are deleted, as Android did in 1.1.1-beta.6. The server keeps forwarding `$snapshot` from older SDKs.
- Masking for a recording the switch starts follows the dashboard (inputs masked, text not, by default), with images unmasked and web views masked whole while inputs or text are: Android's `SessionReplayConfig` defaults. `BillDogReplayOptions` (the host's own recording) still masks everything by default.
- `BillDogReplayOptions.projectId` is optional (pass `""`): the API key decides the project, and a non-empty value is only a cross-check. The doc said apps needed to set it.
- `import BillDogFull` re-exports `BillDogReplay`. No public API was removed: the screenshot recorder's frame methods were internal.
- The dashboard's sampling roll no longer overrides the host's rate. The session's keep-or-drop roll is saved once per session, and the switch usually starts first, so a host `start()` reused it: dashboard 20 % plus host 100 % recorded about 20 % of sessions. A drop the switch rolled is now rolled again, once, at the host's rate, under the same token. A keep is never rolled again. Android has the same fix.
- A recording names the identified user as its customer when the host linked none, read when each chunk ships, as Android's `customerIdProvider` does. Before, a recording the dashboard switch started carried no customer id; the server still attributed it through the device proof.
- The switch's start hops to the main actor instead of running inside analytics' capture lock. When the host takes over the switch's recording, the uploader already draining the shared disk queue is kept, so no chunk goes out twice.
- `BillDogConfig.sessionReplay.intervalSeconds` over 1 s now means one frame per interval. The recorder used to clamp it to 1 fps, so 5 s took five times the frames.
- `SessionReplayManager.isRecording` reports whether a recording is requested (by the host or the switch). React Native's `isRecording()` now reads it, as Android's bridge reads `isReplayEnabled()`, so a recording the switch started counts.

### Fixed — the notifications module before it is registered fails clearly

- BillDogFull's `configure()` now registers `BillDogNotificationsManager.shared` when the notifications module is linked, as it registers analytics. An app that calls it after `configure` without `use(module:)` (as the push guide showed) keeps working, and its opt-in and opt-out now reach BillDog. Registering it is passive: no permission prompt, no notification delegate, no change to tap handling. Those still come only from `optIn()`, `foregroundHandler.install()` or `installLaunchHook()`. Registering `.shared` yourself, before or after `configure`, as the React Native, Flutter and Capacitor plugins do, is unchanged and does nothing more. New: `BillDogSharedDefaultModule`; `BillDogRuntime.useDefault` takes any `BillDogModule`.
- `BillDogNotificationsManager.shared` exists from launch, so an app (or a wrapper) could call it before registering it with `BillDog.shared.use(module:)` and configuring BillDog. It answered half-working and said nothing: `addOutcome` was dropped; `pushSubscription.optIn()` showed the permission prompt and registered with APNs, failed to tell BillDog, and told subscription observers the user had opted in; `optOutAsync()` threw "Invalid SDK configuration. Check your API key and project URL." There is now one rule, readable as `isReady` (registered and configured; false again after `BillDog.shared.reset()`): before it, `addOutcome` / `addUniqueOutcome` and `optIn()` do nothing and log an error (once per call name, and again after a `reset()`); a notification open is held (up to 10) and recorded once `configure` has finished; `optOut()` / `optOutAsync()` remember the opt-out on the device, send it to BillDog when the module is ready, and log / throw `BillDogError.configurationError` saying so. The log line is printed even before `configure` turns the SDK's logger on. Local reminders, the tray and permission reads work any time.

### Fixed — a failed opt-in no longer reads as opted in

- `optIn()` lifted the device's opt-out before asking BillDog, so when `sync-subscriber` failed a user who had opted out read as opted in (`optedIn`, and what React Native and Flutter resolve), and the next launch registered their token again, while the server still had `push_subscribed = false` and delivered nothing. The opt-out is now lifted only once BillDog has the opt-in; a failed request leaves the user as they were, logged. (Every customer starts with `push_subscribed = true`, so a user who never opted out is opted in by the permission.) Subscription observers are told once, after the server answered, and only of a change: a first permission grant used to tell them `optedIn: true` before the request. An opt-out made at the moment the module becomes ready is no longer left behind, and one made while an opt-in request is in flight stands. A guest's (no `logIn`) opt-in and opt-out now reach BillDog: the request named no user for a guest and never left the device. After a background opt-out reaches the registry, subscription observers are told the state again: an opt-in lifting the opt-out at that moment could otherwise leave them with `optedIn: true`.

### Fixed — a cold-start notification tap reaches analytics

- The open the launch hook holds from before `configure` was recorded in the notifications module's `onAllModulesReady`, which runs in registration order: in an app that registered the module before `configure`, analytics (registered by `configure`) and the paywall auto-route had not subscribed yet, so the open was never sent and a paywall push never routed. Held opens are now recorded once `configure` has finished (`BillDogModule.onConfigureCompleted`, a new hook with a default that does nothing).

### Fixed — `presentFeedbackWidget` says what it does

- `BillDog.shared.presentFeedbackWidget(options:)` never showed anything: BillDog has no feedback form, and nothing in the SDK answered the call. It only posts the `present_feedback_widget` signal (`BillDogEventBus.EventTypes.presentFeedbackWidget` and the `billdog:present_feedback` notification, both carrying `options`), and the survey presenter ignores that signal. The method is now deprecated and documented as that signal. To collect feedback, show your own form and send it with `captureFeedback(email:category:message:metadata:)`. Behaviour is unchanged.

### Fixed — one rule for a subscription status change, on iOS and Android

- `onSubscriptionStatusChanged`, `subscription_status_changed` and the bus event now fire only when the status (`active`, `trial`, …) or the set of active entitlement ids changes, the rule Android now uses too (Superwall's `subscriptionStatusDidChange` dedupes the same way). iOS compared five entitlement fields and Android all of them, so a renewal or turning off auto-renew fired `active → active`, and a product bought under an entitlement the user already had fired on Android but not on iOS. Renewal details still reach the app as customer info.
- `subscription_status_changed` now carries `old_entitlements` and `new_entitlements` (sorted ids) beside `old_status` / `new_status`, so a change between two `active` statuses says what changed.
- A cold start that had only the last-known status (no stored customer info) restored it with no entitlements, so the first answer fired `active → active`. The status is now stored with its entitlements and restored with them; an entitlement whose `expiresAt` has passed is not restored (judged as a cached CustomerInfo is). The first such launch after upgrading still fires one `active [] → active [x]`: the status saved by the earlier version has no entitlements beside it.
- `subscriptionStatus` (the observable value) still updates when an entitlement's details change (a renewal's new `expiresAt`), as Superwall's `$subscriptionStatus` does; only the change callback and event follow the rule above.

### Fixed — analytics events name the user the SDK is acting as

- Analytics kept its own saved copy of the logged-in user and sent it as each event's `$distinct_id`. The copy only changed when a sign-in or sign-out reached a registered analytics module, so it fell out of step with the SDK after a relaunch on 1.2.0-beta.1 (the SDK went back to the guest; analytics kept the user), after `switchUser(to:)`, or after a sign-in made while analytics was not registered (Capacitor and Cordova on 1.2.0-beta.1). The server files a named user's events under that user's customer, so the events, and any journey they started, went to a customer the app was no longer acting as. Analytics now reads the SDK's one identity (`BillDog.shared.appUserId`, or the install's guest) and keeps no copy; the old copy is deleted at `configure`. `BillDogAnalytics.identify` called directly (React Native, Flutter, BillDogEng apps) now identifies the SDK through `BillDogIdentity.logIn` rather than analytics alone, and BillDogEng keeps that user across launches. The old copy's user is never acted as, by the Full SDK or BillDogEng: it could name someone the app had signed out or switched away from. An app that signed in only through `BillDogAnalytics.identify` is the guest after upgrading until it calls `identify` again.

### Fixed — one rule for what an anonymous app user id is

- `isAnonymous` is now false for an app user id in RevenueCat's `$RCAnonymousID:` format, such as one a host passes to `logIn` when moving from RevenueCat. Only the SDK's own `$BillDogAnonymousID:` guest id is anonymous: the rule the server applies and the one the relaunch uses to decide whether a user is kept (`BillDogIdentity.identifiedUserId`). Before, such a label was kept across launches and the server treated it as a person's customer, but `isAnonymous` called it anonymous, so the wrappers returned a nil app user id and the Superwall bridge never identified the user. Android has the same fix.

### Fixed — `trackEvent` gates by the event's purpose, as the analytics module and the server do

- With consent required and only some purposes granted ("analytics on, marketing off", no blanket consent), `trackEvent` dropped every event, essential ones (purchases, subscriptions) included, while the analytics module, web and the server's gate keep each event whose purpose is granted. The facade checked only the blanket flag; it now asks `ConsentManager` for the event's purpose, the one rule every gate reads.

### Fixed — the BillDogFull binary registers analytics at `configure()`

- An app on the `BillDogFull` binary (SwiftPM `billdog-ios-spm`, the `BillDogFull` pod, Capacitor, Cordova) that called only `configure()` sent no analytics events at all: no `trackEvent`, no `$identify` at `logIn`, no paywall, purchase or lifecycle events. `configure()` creates the analytics module by class name, and the release build that merges every module into one rewrote that name from `BillDogAnalytics.BillDogAnalyticsManager` to `BillDogAnalyticsManager`, which the runtime cannot find. The build now leaves string literals alone. Apps that register `BillDogAnalyticsManager()` themselves, and the React Native and Flutter plugins (they do), were not affected; nor were apps built from the source package.

### Fixed — a logged-in user is still logged in after a relaunch

- `configure` with no app user id now continues as the user the last launch left logged in, as RevenueCat continues as its cached `appUserID`. Before, the logged-in id lived only in memory: every cold start was the install's guest again (`appUserId` nil from the wrappers, the guest's customer info), until the app called `logIn` again. `logIn`, `identify` and `switchUser` keep the user for the next launch; `logOut` and `reset()` forget them. The id is kept in UserDefaults (`io.billdog.identity.appUserId`); the device proof stays in the Keychain and is still sent with every request.

### Fixed — a `logIn` the server refuses leaves the identity as it was

- `logIn` asks the server for the customer before switching identity, as RevenueCat does. A refused id (`PROOF_REQUIRED` for a BillDog Auth account, any other refusal or server error) now fails with the previous user still signed in. It used to switch first, so the refused id stayed set: `getAppUserId()` returned it, the app read as signed in, and every later call was refused for it.
- With no answer at all (offline), `logIn` still switches to the user and serves their own saved customer info, as before, so an app that calls `logIn` at launch keeps its subscriber's access offline.

## [1.2.0-beta.1] - 2026-11-20

### Fixed — `CustomerInfo.isPaused` is decoded

- `CustomerInfo.isPaused` was always false: it was declared `let isPaused = false`, and Codable never decodes a `let` with an initial value, so the server's `isPaused` was dropped. It is now read from the answer (false when an older answer or cache has none). The pause is customer-wide, so a subscription paused on Google Play reads as paused on iOS too. `CustomerInfo.init` takes `isPaused:` (default false).

### Fixed — billing retry is reported

- `EntitlementInfo.isInBillingRetry` was always false: the server never sent the state. It now sends `state` `billing_retry` and a full `renewalInfo` (grace, billing retry, grace end, lifecycle state) for each entitlement backed by a subscription — this part works with earlier SDK versions too.
- New `CustomerInfo.isInBillingRetry` and `billingIssueDetectedAt` (optional; nil from an older server). An App Store billing retry runs after access ended, when no entitlement is left to carry the flag, so the customer-level value is the one to read for "update your payment method" prompts.

### Fixed — a host purchase the server refused is not a success

- A purchase made by a host controller (RevenueCat, Superwall, the app's own code) whose recording `record-store-evidence` refused (`OWNED_BY_OTHER`, `BUNDLE_MISMATCH`, `SIGNED_TRANSACTION_REQUIRED`, …) now ends `.failed` (`purchaseOwnerConflict` or `receiptValidationError`), as BillDog's own purchases already did (H8). Before, the app and its paywall were told it succeeded although nothing was granted. A purchase the server holds, still queued or awaiting the store stays a success.
- RevenueCat bridge: a RevenueCat `logIn` / `logOut` that failed is applied again before the next purchase or restore, so RevenueCat records it for BillDog's current user.

### Fixed — a consumable a host finished first is recorded (React Native, Flutter, Expo)

- An App Store transaction id whose signed transaction StoreKit no longer returns (RevenueCat's default completion mode finishes a consumable before the React Native or Flutter bridge sees it) is now posted with the device's signed AppTransaction (`app_transaction`, iOS 16+). The server looks the id up with the project's App Store In-App Purchase key and records it only when Apple's transaction carries the same `appTransactionId`, the Apple account that installed the app. Before this, such an id was refused for good (`SIGNED_TRANSACTION_REQUIRED`) and the purchase was never recorded. A transaction made by another Apple account is refused (`APP_TRANSACTION_MISMATCH`). Needs `record-store-evidence` from the same release; iOS 15 is unchanged.

## [1.1.2-beta.5] - 2026-11-18

### Fixed — a restore unlocks only what is active

- A restore tapped on a paywall closes it and reports success only when the customer then holds an active entitlement (Superwall `RestoreFlow`); otherwise the paywall stays open with "nothing to restore". A restore lists what the store or a host controller found — the RevenueCat bridge lists every product ever bought, expired ones included — so a non-empty list no longer counts as access.
- `register(_:from:onFeatureUnlocked:)` unlocks on a restore only when the placement's gate now passes (its required entitlement, else any active one), as RevenueCatUI's `presentPaywallIfNeeded` does.
- RevenueCat bridge: Apple's 12-month commitment plan. A request for `X` buys the upfront plan and `X:monthly` the commitment, matched on RevenueCat's billing plan (`installmentsInfo`), never on `productIdentifier` alone (the same for both plans). A request RevenueCat can't match exactly is "product not found", never another plan.

### Fixed — the RevenueCat bridge (`BillDogRevenueCatIntegration`, not yet published)

- Imports `BillDogFull` only, so it builds against the published binary; RevenueCat floor 5.46.0 (the first with a public quantity API; 5.13.0 is the first with `NonSubscriptionTransaction.store`).
- Consumables: the purchase's evidence carries Apple's signed transaction, read from RevenueCat's `StoreTransaction`, so a consumable RevenueCat finished before returning is recorded. If RevenueCat stops exposing it, configure warns unless Info.plist sets `SKIncludeConsumableInAppPurchaseHistory` (iOS 18+).
- With RevenueCat configured `purchasesAreCompletedBy = .myApp`, BillDog finishes each transaction after its server records it (on every path: purchases, renewals, Ask to Buy approvals). Refused only when BillDog can't own finishing (`finishTransactions` off).
- Promotional offers signed by RevenueCat, and quantity purchases.

### Added — a host purchase controller can leave finishing to BillDog

- `PurchaseControllerProtocol.leavesTransactionFinishingToBillDog` (default `false`): BillDog then finishes every transaction once its server has recorded it, as it does for its own controller. `BillDog.finalizationOwner` is public.
- When BillDog owns finishing, a restored StoreKit 1 transaction (RevenueCat on StoreKit 1 with `.myApp`) is finished too. A restore delivers a StoreKit 1 copy with an id of its own, which BillDog's StoreKit 2 finish never matched, so it was delivered again on every launch. Its evidence comes from StoreKit's history, so finishing the copy loses nothing.
- `PurchaseCapabilities.signsPromotionalOffers`: a controller that signs promotional offers itself gets only the offer id; BillDog no longer signs it first or reports `promotional_offer_not_applied` for it.
- Listens to `customerInfoStream` instead of taking RevenueCat's single delegate, so an app's own delegate no longer disconnects BillDog.
- `switchUser(to:)` logs RevenueCat in, like `logIn`.
- Win-back offers (iOS 18+) are redeemed through RevenueCat when the customer is eligible.
- `restoreOnLaunch` only reads RevenueCat's customer info: no App Store sign-in prompt, no aliasing.
- Distributed with Swift Package Manager only (`scripts/publish-ios-revenuecat-spm.sh`); CocoaPods trunk stops taking new pods on 2 December 2026.

### Fixed — simulated purchases record the buyer's country

- With `BillDogConfig.simulatedPurchases`, each purchase now sends the buyer's country to BillDog: the App Store storefront's (`Storefront.current?.countryCode`, alpha-3), else the device locale's region. Simulated purchases used to be recorded with no country, so Revenue by country showed them as Unknown. When no 2- or 3-letter country is known the field is left out, never guessed. Needs the server's `record-simulated-purchase` with `country` support (an older server ignores the field).

### Added — Apple's monthly plan with a 12-month commitment

- A yearly subscription's monthly-with-12-month-commitment billing plan (StoreKit, iOS 26.4+, not sold in the US or Singapore) is sold as its own product, `"<yearly-id>:monthly"` (RevenueCat's naming). `fetchProducts` / offerings resolve it from the yearly product's `pricingTerms`: `price`, `priceString` and `subscriptionPeriod` are the installment, and `StoreProduct.installmentsInfo` (`InstallmentsInfo`) carries the payment count, installment and total prices and both periods. `purchase(package:)` / `purchase(productId:)` buy it with `.billingPlanType(.monthly)`. Where the plan is not sold, the product is absent and a direct purchase throws `productNotAvailable`; it is never bought upfront.
- `PurchaseParams.billingPlan` / `BillingPlan` (`.upfront`, `.monthlyCommitment`) and `PurchaseCapabilities.billingPlans`: a host `PurchaseController` receives a monthly-plan request only when it declares the capability. The RevenueCat adapter declares it and buys RevenueCat's `X:monthly` product (RevenueCat 5.76+).
- `continueDeferredAppStorePromoPurchase(productId:billingPlan:)` resumes a deferred App Store promoted purchase on the monthly plan.
- `EntitlementInfo.commitment` (`SubscriptionCommitment`: `expiresAt`, `willRenew`, `periodNumber`, `totalPeriods`). Paywall variables `product.isCommitment`, `commitmentPaymentsCount`, `installmentPrice`, `commitmentTotalPrice`, `commitmentPeriod` (+ raw values); best-offer ranking compares a commitment by its total. `purchase_completed` adds `billing_plan`.
- Needs the SDK built with Xcode 26.5+ (Swift 6.3.2, the first SDK that declares the API); older toolchains compile the plan out. Guide: https://billdog.io/docs/commitment-plans

### Changed — one survey at a time, and a reason when none is shown

- `SurveyPresenter.present` shows one survey at a time. A request while another survey is open or loading is refused and the open survey is left alone: the refused request gets `onNotPresented(surveyId, "already_presenting")`, then `onDismiss`. A second request used to overwrite the open survey's handler, respondent and submit, so the two surveys crossed: the wrong respondent was abandoned and the wrong host was told.
- New `SurveyPresentationHandler.onNotPresented: ((String, String) -> Void)?` (a defaulted `init` parameter, source-compatible), called before `onDismiss` whenever a survey is not shown. The reason is a `SurveyNotPresentedReason` constant (`alreadyPresenting`, `disabled`, `consent`, `showOnce`, `sampling`, `intercept`, `recurring`, `waitPeriod`, `displayConditions`, `notEligible`, `noPresenter`: the `snake_case` strings) or, when the server declined this user, the server's own reason (e.g. `audience_not_matched`), which used to arrive as a bare `onDismiss`. `onDismiss` still fires for every survey that is not shown. A journey's survey step reports `not_presented:<reason>`.
- The presenter can't get stuck: when a survey's screen is gone (UIKit refused the present, or the app dismissed it in code), the next `present()` closes it as its Close button would (abandon, then `onDismiss`). A survey still loading is never treated as gone.
- A pushed survey reports a Back-button or swipe-back pop as a close, in the native and web view renderers. A web view survey that dismisses itself after Submit now calls `onDismiss`; it used to skip the host.
- `present` picks an on-screen view controller that isn't already presenting; with none (or a launcher with no window) it reports `no_presenter` instead of doing nothing. Re-opening a survey from its launcher makes that survey current, and a launcher tap refused because another survey is open no longer hides the button for good.

### Fixed — web view surveys finish when a submit fails

- The survey screen bundled in `BillDogSurvey` and `BillDogWebView` is rebuilt with the shared survey fix: after Submit a survey shows its thank-you screen, or a default "Thank you!"; a failed submit keeps the answers with a retry message and a **Close for now** button; closing while a submit is in flight ends as a dismiss instead of hanging.

### Fixed — a paywall purchase applies the offer its own offering pins

- A paywall tap names only a product, and the promotional offer (`appStorePromoOfferId`) applied came from the first loaded package selling it, current offering first. A paywall rendering another offering (a placement's, an experiment arm's) that pinned an offer for a product the current offering also sells charged full price, and an offer pinned in the current offering was applied to a paywall that pinned none. The purchase now takes the package in the offering the paywall rendered, as attribution already did, else the first match.

### Fixed — `user.isEligibleForPromo` is no longer always `false`

- The paywall variable was hard-coded `false`, so a component shown on it (the Builder's Promotional Offer Text) appeared only in the Builder preview. It is now `true` only when a purchase would apply the package's promotional offer for this customer: an offer is pinned (the package's `appStorePromoOfferId`, else the paywall's `promoOfferIdentifier`), the App Store lists it for the product, and the customer has subscribed in the group before (StoreKit lists promotional offers to everyone; Apple meant them for current and lapsed subscribers). Unknown history counts as not eligible, and StoreKit is asked for at most 500 ms. Native and web view paywalls both read it.

## [1.1.1-beta.5] - 2026-11-03

### Added — the Superwall bridge ships

- `BillDogSuperwallIntegration` (`SuperwallBillDogPurchaseController`, a SuperwallKit 4.x `PurchaseController` backed by BillDog) is published for the first time: SwiftPM `https://github.com/billdogai/billdog-ios-superwall.git` (product `BillDogSuperwallIntegration`, exact BillDog version) and the `BillDogSuperwallIntegration` pod. It is a separate package because SwiftPM fetches every dependency a package declares, so SuperwallKit in `billdog-ios-spm` would download into every BillDog app; apps that don't add it are unaffected. Only the bridge's two Swift files ship as source, built with the app against the SuperwallKit it resolves; the SDK stays the binary `BillDogFull`, pinned at the same version. SuperwallKit range: 4.0.3 and later 4.x (4.0.0–4.0.2 named the event type `SuperwallPlacementInfo`); Xcode 26 compiles SuperwallKit 4.14.0 and later only. Built against 4.18.3, whose `PurchaseController` is unchanged since 4.0.0.

### Fixed — analytics batches name the SDK that sent them

- Each ingest batch carries `lib` / `lib_version` (PostHog's `$lib` / `$lib_version`): `billdog-ios` at the SDK version, or the wrapper that runs it (`billdog-flutter`, `billdog-react-native`, `billdog-expo`, …, from `BillDogRuntime.platformInfo`) at the wrapper's version. Native rows were stored with no lib, so their `event_source` was 'other' instead of 'mobile'.

### Fixed — analytics flushes when the app goes to the background

- The queue is flushed on `didEnterBackground` (server `flush_on_background`, default on) and on `willTerminate` (`flush_on_close`), and the background sync is scheduled, whether or not session auto-tracking runs. Both lived in the session tracker, which is off by default, so an app on defaults sent what it tracked last only at its next launch (measured on device: 60–90 s+ late; with the fix, 1 s after Home). posthog-ios flushes on every `didEnterBackground` the same way.

### Added — session replay for the wrappers

- `BillDogReplayOptions.externalFrames` and `BillDog.shared.replay.appendExternalFrame(_:)`: a recording whose frames the host draws and masks itself (the Flutter SDK), encoded and uploaded like screenshots.
- `BillDogReplayOptions.maskAllInputs` (default true): text fields stay covered when `maskAllText` is off.
- React Native text views (`RCTParagraphComponentView`, `RCTTextView`) are masked as text by both recorders.

### Changed (round 3 platform parity)

- **The web-checkout return scheme is app-specific.** `WebCheckoutManager.customUrlScheme` (and the new `BillDogConfig.customUrlScheme`) default to `<bundle id>.billdog` (`CheckoutURLScheme`) instead of the `billdog` every app shared — iOS picks one app when two register a scheme, so a return or redeem link (a bearer token) could open another BillDog app. An app whose `CFBundleURLTypes` still list only `billdog` keeps using it (logged) until it adds its own; incoming `billdog://` links stay accepted in default mode. A scheme the host sets is the only one claimed.
- **One consent path.** `ConsentManager` posts `didChangeNotification` after every write, and `BillDog` drops its kept placement answers on it, so a per-purpose grant, a module's own consent setter or a wrapper calling `ConsentManager` directly (React Native did) has the same effect as `setConsentGiven`. New facade calls `setConsent(for:granted:)` / `hasConsent(for:)` (Android parity).

### Deprecated (could never work; no longer offered by any wrapper)

- `BillDogVirtualCurrencyManager.addBalance`, `deductBalance`, `grantCurrency`, `exchangeCurrency` and `resetBalance` throw `BillDogError.configurationError` at once, without a request. Every wallet write needs the project's secret key and the server answers an app's publishable key 403, so they failed on every device (`/exchange` is retired server-side, and RESET is no transaction type). Virtual currencies are read-only in the client, as in RevenueCat: credit and spend from your server (`POST /v1/virtual-currency/transactions` or `/adjustments`). `getBalance` and `getTransactionHistory(currencyId:)` take a currency code as well as its id. Android: the same.
- `BillDogNotificationsManager.addTag` / `addTags` / `removeTag` / `removeTags` / `getTags`, the alias calls, `addEmail` / `removeEmail` / `getEmails` and `addSms` / `removeSms` / `getSmsNumbers` are no-ops that log one warning; the getters return nothing. They kept their values in memory and never sent them. Tags, email and phone are contact fields only your server may write (`sync-subscriber`, secret key); an alias is `logIn(appUserId)`. Android: the same.

### Added

- `PaywallPresentationHandler.onOAuthSuccess` (public, also an `init` parameter) with a public `PaywallSignIn` (provider, user, email, ID token): the paywall closed after a sign-in made on it that the server verified, with no purchase or restore. Called just before `onDismiss`, from `presentPaywall` and from `register(placementId:from:params:presentationHandler:)`, which reported that close as a plain dismissal. Same shape as Android.

- `BillDogEngSDK.logIn(_:)`, `identify(userId:)`, `logOut()` and `appUserId`: an engagement-only app can identify its user. Push opt-in and notification revalidation, in-app messages, A/B tests and feature flags, and store recording (the purchase's claimant, `storeAccountToken`) used to stay anonymous in BillDogEng, because only the Full facade's `logIn` set the identified user. `logOut()` leaves the install on a new guest, drops the modules' user-scoped state (flags and assignments, in-app triggers, balances, push tags) and resets analytics; a BillDog Auth sign-out in BillDogEng does the same. The identity rules both products share are in `BillDogIdentity` (BillDogCore). Android's billdog-eng has these through billdog-core.
- Social sign-in (`OAuthManager`, `OAuthResult`, `OAuthProvider`, the hosted redirect for Google and Facebook) ships in BillDogEng: it moved from BillDogPaywall to BillDogAuth, which both products link. `import BillDogFull` and `import BillDogPaywall` still reach it unchanged.
- Feature flags record `$feature_flag_called` (`$feature_flag`, `$feature_flag_response`, and `$feature_flag_payload` when the flag has one) once per flag value per session, from `getFeatureFlag(key:)` and `getFeatureFlagVariant(key:)`, as PostHog and the web SDK do. Flag results (MCP `get_feature_flag_results`) count only this event, so native flag results were always empty. `BillDogConfig.sendFeatureFlagEvents: false` turns it off.

### Fixed

- Session replay (`BillDog.shared.replay`, video): frames were black. The capturer rendered a `snapshotView`'s layer, which draws nothing off-screen, so a recording held only the grey mask boxes. It now draws with `drawHierarchy`, as PostHog does.
- Session replay (video): each 5 s chunk waited for its own upload before the next one opened, and frames taken in between were dropped — a 3–4 s hole after every chunk on a phone. The chunk is queued on disk and its upload started without waiting.
- Session replay (both recorders): masks stay on moving content. Mid-scroll, `drawHierarchy` draws the frame on screen while mask rects come from the view tree, and part of a masked view showed beside its box. The masked regions are sampled twice, 25 ms apart (PostHog's settle check): unmoved, the frame is `drawHierarchy`; moved, the layer tree the masks were measured from. New in BillDogCore: `BillDogReplayMaskRegion`, `BillDogReplayMasking.masksAreStill`, `drawWindow`, `swiftUILayerMaskRegions`.
- Session replay (`sessionReplay`, screenshots): frames were 3× the 720 px they are meant to be (~170 KB each, one `$snapshot` event per frame); now 720 px, ~27 KB.
- Push: a tap BillDog's notification delegate recorded is not recorded again when the app also reports it with `onNotificationOpened` (from firebase_messaging's `onMessageOpenedApp`, which forwards taps through the delegate it wraps, or from its own `didReceive`). It was counted twice. The key is the BillDog notification id and the tapped button (`action_id`), held until the app reports that tap once or the module resets, as Android does (`autoRecordedOpens`).
- `BillDogRevenueCatIntegration`: a purchase no longer fails when RevenueCat's offerings cannot be loaded. BillDog owns the paywall, so a RevenueCat project often has no offerings, and RevenueCat then fails the offerings fetch (as it does offline); that error was rethrown before the bare-product fallback ran, so nothing could be bought. The package from the offerings is still preferred (RevenueCat's offering attribution); otherwise the product is bought directly, as Android's adapter always does.

- In-app messages: a fullscreen message lays its content out from the top, below the ✕. The content stack was stretched to the full screen height, so the title label took the spare height: the title floated mid-screen and the body and buttons were pushed to the bottom (and the title's frame reached under the ✕). The ✕ now has its own row, read as "Close" by VoiceOver.
- A purchase through `BillDogSuperwallIntegration` is attributed to the BillDog offering behind the Superwall paywall on screen, when `SuperwallBillDogPurchaseController(offeringMap:)` names it (Superwall paywall identifier → BillDog offering identifier). Superwall presents its own paywall, so no BillDog paywall was on screen and a product sold in more than one offering (experiment arms, a seasonal offering) was credited to the first loaded offering selling it — the wrong offering and placement. A purchase with no mapped paywall on screen, or whose mapped offering is not loaded or does not sell the product, is attributed as before (the last two log a warning). New: `PurchaseParams.presentedOfferingContext` (`Builder.with(presentedOfferingContext:)`) names the offering a `purchase(params:)` is attributed to, ahead of the first loaded offering selling the product, as a package's own context does (RevenueCat `PurchaseParams.Builder.presentedOfferingContext`); `SuperwallBillDogBackend` gains `purchase(params:)` and `getOffering(identifier:)`, and `SuperwallStatusSink` `presentedPaywallIdentifier` (defaulted, so existing conformers compile).

### Added (also in this release)

- `BillDogConfig.setProxyURL(_:trustedForProofs:)` / `BillDog.shared.setProxyURL(_:trustedForProofs:)`: an opted-in proxy also gets the customer proofs (the BillDog Auth session, the device key), so customer-scoped calls such as in-app account deletion work through a proxy you run. Behind a proxy the SDK withheld them, and those calls answered `PROOF_REQUIRED`. Default `false`: unchanged. The proofs go only to the proxy's exact scheme, host and port, over https (plain http only to a loopback or private-network host in a DEBUG build of the SDK); otherwise the trust is refused and logged, and the proxy still routes. Setting the proxy again without the flag, or clearing it, withdraws the trust. `setProxyURL` returns whether the trust was granted (`@discardableResult`), and a refusal made before `configure` is logged once `configure` turns logging on.

### Fixed (also in this release)

#### Identity and auth

- `logOut()` ends a BillDog Auth session held for the signed-in person. The new guest kept sending that session, so the server answered the guest as the signed-out person (their customer info, and any purchase, push token or attribute write), and the session stayed live. It is now signed out locally and revoked on the server, in `BillDog.logOut()` and in BillDogEng's `logOut()`.
- `reset()` revokes the stored BillDog Auth session on the server as well as clearing it, and clears the published `customerInfo` and `configurationStatus`, as Android does. A feature-flag or customer-info answer that was in flight for the previous user is never applied to the new one; `refreshSubscriptionStatus()` published its answer with no identity check.
- A BillDog Auth sign-in (a wall's sign-in button included) refreshes customer info at once. The SDK kept the guest's cached customer info until its next refresh, so a returning subscriber who signed in on a wall stayed unentitled and a gated `register` showed them the paywall again.
- `getCustomerInfo(fetchPolicy: .fetchCurrent)` and `invalidateCustomerInfoCache()` publish what they fetched to `BillDog.shared.customerInfo` and `subscriptionStatus`. A grant or revoke made from the dashboard was returned by those calls but not shown in the published values until a cold relaunch.
- `setUserAttributes` saves custom attributes on the server. Every write was answered "No attributes to update" and nothing was stored. Values are now kept on disk per user until the server has them, sent together, resent with the next write and on foreground or launch if a write failed (a rejected value is not resent), and merged on the server; `nil` removes a key, and `getUserAttributes` returns the stored values.
- Sign in with Apple passes the name Apple discloses (only on the first authorization) to BillDog Auth, so the account keeps it. It was dropped.
- A sign-in on a wall that fails says so on the button ("Couldn't sign in. Try again.", localizable) for a few seconds; the spinner just stopped before. A user cancel shows nothing: the SDK now tells the wall when the user cancelled.
- When consent is required and not given, email, phone, name, custom attributes, attribution, IDFA and the push token are refused like the other identity setters, as on Android.
- `logOut()` and every identity change report the subscription status change to the delegate, clear each module's user-scoped state, and the A/B module drops `setUserId` and reloads flags for the guest. Virtual-currency balances are cached per app user and dropped on an identity change.

#### Paywalls and purchases

- WebView paywalls render in the WebView. The prebuilt `BillDogFull` / `BillDogEng` frameworks (SwiftPM, CocoaPods and every wrapper) could not find the WebView renderer by name and logged "WebView rendering requested but BillDogWebView module not available. Falling back to native.", so every WebView wall was drawn by the native renderer, where a sign-in button does nothing. Response caching and the default analytics module were found the same way and are fixed too.
- Paywall taps keep working after the page's JavaScript garbage-collects. The message bridge was lost, and every tap after that was ignored (a wall's Google sign-in button spun forever).
- A Purchase action with no product, inside a button or package that names one, buys that product. Tapping an "Annual" button bought Monthly when its label sat in a stack with a product-less Purchase.
- A Purchase with no product, on a wall with several packages and nothing selected, buys nothing and reports a failed purchase (logged), instead of buying the offering's first package. A wall with exactly one package still buys it.
- A failed purchase's alert shows the SDK's message, not "The operation couldn't be completed. (BillDogFull.PurchaseError error 3.)", and a thrown `PurchaseError.userCanceled` counts as a cancellation (no alert).
- `PurchaseResult` and `RestoredPurchase` carry `originalTransactionId`; it was always `nil`.
- An explicit purchase always records the transaction on the server. A transaction an earlier automatic sync had been refused for was answered from the local record, so the purchase reported success without reaching the server.
- `BillDog.shared.handleUrl(_:)` redeems web-checkout return links (`redeem/<token>`, and a success link nothing was waiting for), as `handleDeepLink` does. It answered `true` and redeemed nothing.
- `onPaywallSkipped` is called on every `register` skip, from both variants.
- `getPaywall` installs the SDK's paywall delegate (one you set wins), and a SwiftUI `PaywallView` with no `onButtonPress` runs Purchase and Restore itself. Its impression carries `offering_id`, `offering_identifier` and `placement_id`, as the SDK-presented paths do.
- Cancelled, failed and pending purchase callbacks and events name the store product that was resolved.
- `upgradeSubscription` / `downgradeSubscription` buy the sibling plan on the App Store, as the paywall does; they called a server-only endpoint and always failed. `previewSubscriptionUpgrade` is deprecated and throws a server-only error at once.
- `register` reports `oauthSuccess` when a wall closes after a verified sign-in on it; the case was declared and never produced. A placement with no paywall fails with a typed error (`BillDogError.isNoPaywallConfigured`, `NoPaywallConfiguredError`, wire code `NO_PAYWALL_CONFIGURED`). `.proofInvalid` carries `proof` and `.purchaseOwnerConflict` carries `retryable`, as on Android.
- A JSON or wrapper number 0 or 1 is read as a number, not a Bool: `getBalance` threw for a balance of 0, `getAllCurrencies()` dropped every currency at 0 or 1, and survey answers, offering metadata and paywall properties of 1 / 0 were sent as `true` / `false`.
- Virtual-currency history rows keep their `metadata` and real time (fractional-second timestamps read as "now").
- The `BillDogFull` pod and the SwiftPM package no longer add `lottie-ios`. The SDK links its own Lottie, so apps got two copies (158 "Class … is implemented in both" warnings at launch, with either copy running). An app that uses Lottie itself now adds it itself.

#### Feature flags

- Every flag getter starts this launch's flag fetch when none was asked for: flags read false forever on a module a wrapper registered, and flag-gated surveys were hidden. `logIn` reloads flags for the signed-in user (an answer in flight for the guest was dropped and nothing asked again, so `waitForFlags` returned false). Flag requests name the platform, SDK version and app version, so the dashboard's platform and app-version conditions match.
- `ab_variant_assigned` is sent after the assignment is stored and carries `variant_name`, `is_control` and `config`.
- A flag-gated survey uses the registered A/B module's flags when no resolver is set.

#### Push and journeys

- Push delivery and opens reach the dashboard. Each push carries one BillDog notification id; the notification service extension sends its delivery receipt before handing the content back. `NotificationClickResult.notificationId` is that BillDog id (`requestIdentifier` keeps the system id).
- The notification service extension reads its App Group from the Info.plist key `BillDogAppGroupIdentifier` when no code sets `BillDogNotificationDeliveryConfig.appGroupIdentifier`. An extension whose principal class is `BillDogNotificationServiceExtension` itself had no way to set it, so it never reported a delivery.
- Push action buttons work (up to three, each with a title and URL, shown through a per-push category), and a push's action URL, or the tapped button's, opens on tap; `opensActionURLOnTap = false` turns that off.
- A tap that arrives before a click handler is set is held and given to the first handler (the latest one only); `clearClickHandler()` is new. `BillDogNotificationsManager.installLaunchHook()` installs the SDK's notification delegate while the app launches, so the tap that cold-launches the app is recorded (Info.plist opt-out `io.billdog.notifications.LAUNCH_HOOK` = `false`).
- `optedIn` survives a relaunch: it follows the saved opt-out and the last permission read, not an in-memory flag. An opted-out install no longer turns its token back on at the next token callback.
- The push token moves to the new customer on `logIn` / `logOut` / `switchUser`, and BillDogEng can register one: `BillDogEngSDK.setDeviceToken(_:)` (Data or hex String). `setDeviceToken(String)` on the Full facade registers the device too.
- Post-purchase reminders are opt-in: `BillDogNotificationsManager.autoSchedulesPurchaseReminders` (default `false`). A purchase used to schedule a local renewal or expiry reminder by itself, in every app that registers the notifications module (every Flutter, React Native and Expo app). Reminders you schedule yourself are unaffected, and a purchase still cancels the reminders of what was bought.
- The notifications module reads and writes the SDK's consent (the `messaging` purpose) instead of its own copy.
- A journey step that arrives with no screen to show it on is kept and shown when the app becomes active; it was handed back and never delivered again. A journey survey step its gating declines is reported, instead of parking the journey until it expired.

#### Session replay

- Views whose accessibility identifier contains `bd-mask` are masked by the video recorder, as by the screenshot recorder and Android; a mask marker wins over an unmask. SwiftUI `Text` and `Image` are masked by both recorders, and the new `.billDogReplayMask()` modifier masks any SwiftUI view.
- After `logOut()`, the next user's recording is stored; every chunk was refused because the previous customer stayed linked.

#### In-app messages

- A button tap reports `closingMessage = true` for every button (the message always closes), not only for a dismiss button.
- A bottom-sheet message fills its sheet. It drew a second card and grabber inside an empty sheet.
- A bottom sheet the user swipes away or taps outside is reported as dismissed. Every later message stayed queued and none showed.

#### Surveys

- A survey closed by swiping its sheet down or tapping outside it is abandoned and reported to `onDismiss`; the respondent stayed in progress and the app heard nothing.
- A survey closed while its submit is still in flight is completed, not abandoned, and the app hears `onComplete` (or `onError`) before `onDismiss`.
- Partial answers are saved one at a time, in order, and submit and abandon wait for them. Overlapping saves could store an answer twice, or lose the last page's answers on an abandon.
- Event-triggered surveys (`registerEvent`, armed triggers) announce presented / dismissed / completed, so the wrappers' survey listeners and analytics hear them.
- Rating questions draw the number of stars the builder set (`scale`); a 7- or 10-point rating showed 5 stars.
- Typed answers are readable in dark mode (iOS 16 and later); they were dark text on a black box.
- Text answers show their placeholder ("Type your thoughts here…" or the survey's own) and are labelled with the question for VoiceOver.
- VoiceOver reads each rating star as "N of M stars" (localized) and reports which star, Yes/No, NPS and thumbs answer is selected.

## [1.1.1-beta.4] - 2026-10-24

### Added
- `BillDogConfig.showsPurchaseFailureAlert` (default `true`): when a purchase tapped on a BillDog paywall fails (not cancelled, not pending) the SDK shows an "An error occurred" alert with the error, and when a restore tapped on it finds nothing, "No Subscription Found" (Superwall `shouldShowPurchaseFailureAlert` parity). Before, the paywall stayed exactly as it was and the button looked broken. Set it to `false` if the app shows its own message from `BillDogDelegate.onPurchaseFailed` / `onRestoreCompleted`.
- `BillDog.register(placementId:from:params:presentationHandler:)`: follow a placement's presentation live through a `PaywallPresentationHandler` (Android parity). `onSkip` reports `.userHasEntitlement`, `.holdout` and `.noPaywallConfigured`; a presented paywall reports `onPresent`, `onPurchaseSuccess` (`.keepOpen` honoured), `onRestore`, `onDismiss` and `onFinish` as they happen, each naming the placement. `PaywallPresentationHandler` gains `onLoadingStateChange` (`.loading` / `.ready` / `.failed`) and `onFinish`, which every presentation now calls.
- `PaywallAlreadyPresentedError` (`code` `PAYWALL_ALREADY_PRESENTED`): see below.

### Changed
- A top-level presentation while a BillDog paywall is on screen, or while another is still loading, is refused: the handler's `onError` (and `register`'s `.error`) gets `PaywallAlreadyPresentedError`, the call returns `false`, and the paywall on screen is untouched. So is a presentation from a view controller that is not in a window or is already presenting. A second presentation used to overwrite the state of the paywall on screen (its Purchase button stopped working) and return `true` for a `present` UIKit refused. A wall presented from the paywall in front still stacks when it is a "Show Another Paywall" tap or `presentPaywall(wallId:from:)` (post-purchase "show paywall"); `presentPaywall(identifier:from:)` and `register` from the paywall in front no longer stack a second copy.
- Native paywalls show trial and introductory-offer copy (`.automatic`) only to users StoreKit calls eligible; unknown eligibility counts as ineligible (RevenueCat parity). The SDK's own presentations now pass StoreKit's eligibility to the paywall; a host that builds `PaywallViewController` / `PaywallView` itself should pass `trialEligibility`.

### Fixed
- `register(placement:) async` no longer throws "timed out" while its paywall is on screen: the 30 s bound covers resolving the placement only, and the result (a purchase included) is returned whenever the paywall closes. Every hybrid bridge awaits this call.
- A gated placement waits (at most 5 s) for the current user's customer info before deciding its gate, in `register`, `getPaywall(forPlacement:)` and `getPresentationResult(forPlacement:)`. After a cold launch nothing had loaded it, so paying subscribers were shown the paywall. If it cannot be loaded in time the request fails with an error and nothing is shown or unlocked (Superwall parity).
- A paying subscriber who is offline at a cold launch gets through a gated placement. Each placement's last-known gate (`gated` + `required_entitlement`) is kept per user on the device; when the server cannot be reached (no connection, a lookup, connect or timeout failure — never a server answer such as the 403 withheld or a 5xx) and that gate is a gate, the customer info on the device decides it: holding the required entitlement (or any active one when it names none) reports `.entitled` / `onSkip(.userHasEntitlement)`, runs `register`'s feature closure, `getPresentationResult` says `.userSubscribed`, `getPaywall(forPlacement:)` throws `PaywallSkippedError(.userHasEntitlement)` and `hasAccessForPlacement` answers `true`. Anything else still fails as before; an ungated or never-resolved placement is never unlocked offline, and one user's gates never answer for another (Superwall falls back to its persisted config the same way). A customer restored from disk counts as known for the gate's wait also when the server names it by another of its ids.
- A double tap on a paywall's Purchase or Restore runs it once (two `purchase_completed` events and two host callbacks before).
- A purchase on a placement's paywall is credited to the offering, placement and experiment that paywall was presented with, also when the current offering sells the same product. `paywall_presented` carries `placement_id`.
- A paywall kept in memory is fetched again in the background once 5 minutes old, and a paywall the server reports gone or inactive is dropped from memory and disk. A republished or unpublished paywall shown by identifier or UUID stayed as first fetched until the app was killed.
- WebView paywalls on a non-USD storefront showed prices in US dollars: every package and its `product` now carry the store's `currencyCode` / `currency_code` and localized `price_string` / `priceString`.
- Per-month, per-week, per-day and per-year price variables use calendar units (a year is 12 months, 52 weeks, 365 days): an annual $59.99 plan read "$4.93/mo" instead of "$5.00".
- A downloaded renderer update is validated on its whole content; every update was rejected (the check read the first 4 KB) and re-downloaded 30 minutes later.

- Customer info belongs to the user it was fetched for. `configure()` restores the current user's own cached customer info from disk before anything reads it, so `hasEntitlement`, `register` gates, `entitlementsForProduct`, `subscriptionStatus`, `customerInfo` and `getCustomerInfo()` (offline too) reflect a subscriber's access at launch; it is read from the server at launch when missing or older than five minutes. Nothing restored it: a subscriber was shown the paywall at every launch until something fetched. An answer that arrives for a user who is no longer current (a read in flight across `logOut`) is dropped instead of becoming the new user's customer info, and `logIn` / `switchUser` switch to the new user's own cached customer info (or none) before fetching, so a failed fetch no longer leaves them with the previous user's entitlements. `switchUser` keeps other users' cached customer info on disk for when they return, and `invalidateCustomerInfoCache()` (run after a web-checkout redemption) and a StoreKit refund/revocation forget only the current user's cached customer info before reading it again; they wiped every user's. `subscriptionStatus` and `customerInfo` follow the identity too: `configure`, `logIn`, `switchUser` and `logOut` show the current user's own cached customer info and status, else that user's own last-known status, else `.unknown` — never the previous user's. The last-known status is kept per app user id (it was one device-wide value, restored for whoever launched next) and every user's is wiped at `logOut`. `.cachedOrFetched` (the `getCustomerInfo()` default) refreshes in the background only when its cache is over five minutes old (RevenueCat), not on every call.
- A purchase by product id from a paywall on screen is credited to the offering that paywall rendered. When the SKU was in more than one offering (experiment arms, a seasonal offering), it was credited to the first cached offering selling it — the wrong offering and placement, under the right `paywall_id`. An explicit package's context still wins; with no paywall on screen nothing changes. `OfferingManager.presentedContext(forProductId:renderedOffering:)` takes the rendered offering (Android parity).
- A purchase that fails by throwing — StoreKit offline, parental controls, a storefront that does not sell the product, an unknown product, a transaction that fails verification, or a host `PurchaseController` (including `purchase(custom:)`) that throws — now calls `onPurchaseFailed` and sends `purchase_failed` once, as a returned `.failed` does (Android parity); `purchase()` still throws it. Only a recording refusal reached either. The delegate receives BillDog's failures as `BillDogError`, as for `.failed`. A cancel StoreKit throws instead of returning (`StoreKitError.userCancelled`, `SKError.paymentCancelled`), or a host controller throws (`PurchaseError.userCanceled`, `BillDogError.userCancelled`), returns `.cancelled` and calls `onPurchaseCancelled` instead of throwing; a thrown `PurchaseError.pending` returns `.pending`. Every other error StoreKit throws leaves `PurchaseManager` as a `PurchaseError` (`networkError`, or `storeKitError` with the store's code) instead of raw.
- Journey actions across an identity change: after `logOut`, an answer to the signed-out user's poll still in flight is no longer delivered (their step reached the next guest), and a result report of a step already run is no longer cancelled by `logIn` / `switchUser` / `logOut` (its result was lost, or — with the action still marked delivered — never sent). A replaced poller's report is no longer dropped when the poller is released. `reset()` cancels every poller's unsent reports, including one queued just before it.
- Fonts from an older paywall config's family map (`resources.fonts: { "Inter": { weights: [...] } }`) load as the server serves fonts: one face per weight, each with the Google Fonts CSS for that one weight, regular weight first. Each weight fetched the same multi-weight CSS. A family with an uploaded file is one face.
- A tab label in a custom font draws the face of its weight (a bold tab drew the regular face). A family name with non-ASCII letters is UTF-8 encoded in the Google Fonts URL, as the server encodes it; a face's weight may be a decimal or a numeric string.
- Session-replay uploads, the WebView survey page's API base and the notification service extension's delivery event follow the proxy (`setProxyURL`) and the environment; they used the production URL always. Relative paywall asset paths resolve against the proxy's host when one is set (`BillDogConfig.activeFunctionsBase` / `assetHostRoot`).
- A `setProxyURL` URL that already ends in `/v1` is used as given; `/v1` was appended always, so `https://proxy.example.com/v1` became `…/v1/v1`. A bare host still gets `/v1` (`BillDogConfig.functionsBase(forProxy:)`, the same rule as Android and React Native).
- A `configure` with no `BillDogConfig.logLevel` puts a level an earlier configure set back to the default (`.info`); it kept the old one, so a React Native or Flutter app that removed its `logLevel` (each change reconfigures) went on logging at it. A level set directly on `BillDogLogger` is left alone.
- Analytics applies the dashboard's **Session timeout** (default 300 s): an event after that long without one, or after 24 hours, starts a new session, and returning to the app after the timeout records `$session_start` for it. The setting was read and never used; a session lasted as long as the process. The session also outlives the process: iOS suspends and kills backgrounded apps freely, and a launch within the timeout continues the visit instead of starting another. Each session gets exactly one `$session_start` — however it began (a launch, the timeout passing while the app stayed open, an opt-in) — and `$app_backgrounded` / `$session_end` durations run from the session's start. The timeout (the client override or the dashboard's) is clamped to 60 s – 24 h: 0 made every event its own session.
- `survey_presented` was recorded twice per presentation when analytics was registered (once from the event bus, once by the survey presenter); it is recorded once, and so is `promotional_offer_not_applied`. The bus copy of `survey_completed` (recorded server-side) is no longer sent either. Bus events whose record is made elsewhere carry `BillDogEventBus.recordedElsewhere` / `RECORDED_ELSEWHERE`.

### Changed — a product StoreKit does not sell fails on every key; simulating is opt-in
- A test key used to turn "StoreKit returned no product" into a synthesized success (a
  `sandbox_<uuid>` transaction): the app was told it purchased, its paywall closed as
  purchased, post-purchase actions ran and `purchase_completed` was sent, while nothing was
  charged and no entitlement was ever granted. It also hid real misconfiguration (a SKU
  StoreKit does not sell) exactly while the app was being tested. That fallback is removed: the
  purchase fails, on every key, with an error naming the id StoreKit was asked for and what to
  check.
- New: `BillDogConfig.simulatedPurchases` (default false), RevenueCat Test Store parity. On a
  test key every purchase is simulated: no Apple sheet, nothing charged, and BillDog records it
  on the server as a simulated SANDBOX purchase that grants its entitlements, so the app's
  customer info matches what it was told. Results carry a `sim:` transaction id, every
  purchase event carries `simulated: true`, and none carries revenue. Ignored with an error
  on a live key; a `purchaseController` passed to `configure` wins over it. Needs the
  `record-simulated-purchase` edge function.
- A sandbox purchase is no longer also posted to `sdk-create-test-purchase` (the dashboard
  test-store table). Real sandbox purchases are recorded once, in the purchase ledger.
- `bd_test_` is no longer treated as a test key: the server accepts only `bd_public_test_` /
  `bd_secret_test_` (as Android already did).

### Fixed — a Paywall Builder purchase button asked StoreKit for the wrong product
- The Builder's Purchase action names its product by the BillDog `product_identifier`
  (`sbx-sub-monthly`), which StoreKit does not sell; the App Store SKU is
  `app_store_product_id` (`io.billdog.sbx.sub.monthly`). Only a package identifier was mapped
  to the SKU, so the tap queried StoreKit with the BillDog id: product-not-found on a live key,
  and on a test key the sandbox simulator's synthesized success, with no Apple sheet and
  nothing recorded.
- Every purchase path now resolves its product reference to the SKU before StoreKit:
  `purchase(productId:)`, `purchase(params:)`, `purchase(package:)`, paywall taps (native and
  WebView), consumables, and the observer-mode `observePurchase*` calls. A SKU, a package
  identifier, a `product_identifier` or a `products.id` all resolve, across every loaded
  offering and the offering a placement wall sells; an id no package knows is used as given,
  as the SKU.
- The purchase's offering attribution, price and promotional offer follow the resolved SKU.
- A tap with no product falls back to the wall's first package by its SKU, not its BillDog id;
  a WebView tap naming only its `packageId` purchases that package.
- The game-controller "select" on a native wall purchases the selected product. It sent the
  literal `controller_select` as the product id.

### Fixed — test walls and attribution follow the purchased SKU
- Draft (`fetchPaywallDraft`) and preview-link (`fetchPreviewPaywall`) fetches now name the
  platform, so the server serves their purchase actions by the App Store SKU, as it does for a live
  wall. Previously only the SDK's own resolver mapped a draft or preview wall's purchase.
- A purchase's offering attribution is resolved through the same `StoreProductReference` as the
  purchase, then credited to the package selling that SKU. The lookup had its own matcher, which
  knew no Builder `product_identifier` or `products.id`, so attribution and the purchased SKU
  could disagree.

## [1.1.1-beta.3] - 2026-10-17

### Fixed — a `configure()`-only app sent no analytics
- `BillDog.shared.configure(config:)` registers the analytics module when the app has not
  registered one. It registered none, so `trackEvent` reached no uploader and the SDK's own
  paywall, purchase and lifecycle events went out on the event bus to no subscriber: an app
  following the dashboard's Quick Start (`configure` + `register(placementId:)`) sent config,
  identity and experiment assignment, and not one event.
- An analytics module the app registers itself still wins. Before `configure()`, the SDK
  registers none; after, the app's replaces the SDK's, which stops recording (timers, trackers,
  bus subscription) and leaves its queued events to the replacement. Apps and bridges that call
  `use(module: BillDogAnalyticsManager())` after `configure()` keep working unchanged.
- New: `BillDog.shared.analytics` (`BillDogAnalyticsManager?`), the module events go through.

### Fixed — a journey action delivered twice across an identity change
- An action the guest's poll delivered was delivered again by the poll `logIn` (or `switchUser`,
  `identify`) starts: each identity got a new poller with its own record of delivered actions,
  and once the guest is adopted the server returns the same pending action to both. The host ran
  one journey step twice. The record is now shared by every poller the install has, and emptied
  only by `reset()`; reporting or releasing an action still removes it.

### Added — feature flags without setup, and a way to wait for them
- `BillDog.shared.abTest` (BillDogFull): the A/B test manager, the app's own if it registered one,
  otherwise created and registered on first use. Not at `configure()`: its `experiment-config`
  fetch enrols the user in every running experiment.
- `BillDogABTestManager.waitForFlags(timeout:)` (default 5 s) returns once this launch's flags
  have arrived (`true`), or on timeout or failure (`false`, getters answer from the cache).
  `isReady` reports the same without waiting. Replaces `await getVariant(experimentId: "")` as
  the way to wait.
- `BillDogABTestManager` no longer needs `setUserId`: without it, flags and experiments are
  evaluated for the SDK's identity — the identified user, else the install's anonymous id — once
  the app asks (`waitForFlags`, `refreshExperiments`, `BillDog.shared.abTest`). `configure()`
  alone still fetches only for a `setUserId` id, so a module the RN bridge or the Inspector
  registers for every app enrols nobody.

### Fixed — every package of a bound product list is shown
- A product list bound to the offering (`bindToPackages`) drew only its authored cards, so a
  package added to the offering (a new lifetime plan, say) never appeared until someone added a
  card in the builder. A package beyond the authored cards now gets a copy of the last card:
  its own ids (`__pkg<n>`) and selection state, filled from its package like any card. Fewer
  packages than cards still shows the first N, and a copy of the badged card shows no badge.
  The same rule runs on iOS, Android and the web, pinned by a shared conformance suite.

### Fixed — a one-time product's card shows no period
- A lifetime or other one-time product's period is empty; its card showed a bare "/". It now
  shows nothing, as on the web.

### Fixed — shadows and theme colours drawn as designed
- Shadow geometry authored as `{value, unit}` (what the builder exports) was read as missing,
  so a default shadow became a hard 4 pt copy under the element and an authored one lost its
  numbers. It is read as a unit value now, and no non-zero geometry means no shadow.
- An unresolved `var(--x)` colour no longer draws transparent: the component's theme fallback
  is used. A theme token left in the configuration (e.g. `hsl(var(--muted-foreground))`) is
  resolved against the palette in effect when the paywall is rendered.
- `hsl(… / 50%)` is drawn at 50 % alpha, not opaque.

### Removed — `ImmediatePaywallHandler`
- **BREAKING**: `ImmediatePaywallHandler` (BillDogWebView) is removed. Nothing in the SDK called it,
  and nothing stored the "immediate" paywall ids that `shouldShowImmediately(paywallId:)` read, so
  it always answered `false`.

### Fixed — signing in keeps the user's cached paywalls
- `logIn` and `switchUser` keep the incoming user's own cached paywalls (memory and disk) and
  drop every other identity's. They cleared the whole cache, although it is keyed by user; and
  identity starts each launch as the install's guest, so an app calling `logIn` at every launch
  discarded the disk cache the user built last session, and its first paywall went to the
  network. `logOut` still clears everything.

### Fixed — the first request after the app returns from the background
- A request that fails with "The network connection was lost" is sent once more. The server
  closes idle connections while the app is in the background, and the first request after it
  returns can go out on one of them. URLSession sends only a GET again by itself; every BillDog
  call is a POST, so on a device `fetch-paywall` failed this way and the paywall did not open.
  Covers paywall fetches, journey action polling, `post` (placements, customer info, store
  evidence) and analytics uploads. `auth-token` and the other calls made through
  `post(endpoint:body:customHeaders:)` are not sent again: a refresh rotates the token, and
  sending one the server may already have rotated can end the session.

### Changed — WebView paywalls open on a renderer page started ahead of time
- Once the app has fetched a wall that draws in a web view, BillDogWebView starts one renderer
  page off screen, and the paywall screen shows that page and only injects the paywall. Every open
  used to build a web view, read and scan the ~3 MB renderer file on the main thread, and load it.
  One page is kept; the next is started after one is shown. It is released on a memory warning and
  on `reset()`, and started again when needed. `PaywallPrerenderer.enabled = false` turns it off.
- The renderer file is chosen off the main thread, once per downloaded renderer.
- The pool no longer starts a hidden web view for every fetched wall (native walls included); the
  paywall screen never used them. `WebViewPoolManager.registerPaywall` is kept for apps that call it.
- A paywall web view whose content process ends loads the renderer again instead of staying blank.
- After `BillDog.reset()`, BillDogWebView listens for fetched paywalls again once it is configured;
  it used to stop warming WebView paywalls until the app restarted.

### Fixed — paywall images and fonts warmed before display
- Every image a paywall's server manifest lists (every device layout's, up to 64) is warmed.
  The list was cut to 12 after every URL had been marked warmed, so images 13+ were never
  requested — by that fetch or any later one.
- An image that failed to warm (an error or a non-2xx answer) is tried again on the next fetch.
- A paywall with fonts and no images has its fonts warmed; it returned before reaching them.
- Media is warmed for the renderer that draws the wall — the route the paywall screen takes
  (`resolvedRenderStrategy`). A wall drawn in a web view because of its `render_mode` was
  warmed into the native image cache, which the web view does not read.
- A native wall's image is warmed again on its wall's next fetch whenever it is no longer decoded
  in memory. It used to count as warm for the life of the process, though the system empties the
  decoded image cache when memory runs short and the image disk cache trims itself to its size: the
  paywall then drew a placeholder before the image, or downloaded it. Whether an image is ready is
  now asked of the cache: decoded → skipped; bytes still on disk → decoded from there with no
  request; neither → downloaded.
- A WebView wall's image or font is warmed again on its wall's next fetch once 5 minutes have
  passed since it loaded. It used to count as warm for the life of the process, so once it left
  the web view cache (WebKit trims the cache to its size; an app can clear web data) the paywall's
  page downloaded it while drawing. WebKit cannot say whether a URL is still cached; warming one
  that still is reads it from the cache and sends no request.
- A WebView wall's images and fonts are warmed in the web view cache, where its page reads them
  (measured: a warmed image is not requested again by the paywall's page). The warmer stopped at
  12 images, marked the wall warmed before anything had loaded — so a failed load was never tried
  again — and warmed no fonts. Each image and font is now marked warmed only once it loaded, and
  a Google Fonts sheet is warmed with its font files.

### Fixed — a paywall's offerings, prices and intro eligibility are ready before it opens
- Offerings are served from cache and refreshed in the background once older than 5 minutes
  (up to a day), instead of making the next paywall wait for a refetch. They are refreshed on
  return to the foreground and for a newly signed-in user, and another user's are never served
  (`logIn` did not drop them).
- StoreKit intro eligibility is asked for when offerings arrive and kept, instead of at every
  paywall open (`injectPackagesIntoRendererJson` and the native products component each asked
  StoreKit again). Refreshed in the background after 5 minutes; dropped and asked again
  whenever the caller's active entitlements change — a purchase here or on another device, a
  restore, a web redemption, a renewal, an expiry. An answer being fetched when that happened
  is not kept. The 500 ms wait for an answer not yet kept now holds even when StoreKit is slow.
- A placement's offering is enriched from the StoreKit products already fetched; only products
  not yet known are asked for.

### Changed — `register` presents a preloaded placement at once
- `register` acts on the answer it kept for the placement — from `preloadPaywalls(forPlacements:)`
  or the previous `register`, for the same user, params and request context, up to 30 minutes
  old — without waiting for the server, and asks the server again in the background so a
  targeting change reaches the next presentation. It asked `get-wall-for-placement` on every
  call, even right after a preload.
- Kept answers are dropped when the user, their attributes (`setUserAttributes`), their consent
  or their active entitlements change — however they changed: a purchase here or on another
  device, a restore, a web redemption, a renewal, an expiry. An answer being fetched when one of
  these changed is not kept. A gated wall's entitlement gate is still checked on the device at
  every `register`.
- The placement manager is created behind a lock: a purchase completing off the main thread,
  a preload and a first `register` could initialize the old `lazy var` at once. `reset()`
  releases it, so the next `configure` keeps nothing from the previous one.

## [1.1.0-beta.3] - 2026-10-12

### Fixed — `$app_open`
- `$app_open` is sent once per launch, the first time the app is active. It was sent on every
  inactive→active transition (Control Center, a system alert, Face ID), and never when BillDog
  was configured after the app was already active. A return from the background is still
  `$app_foregrounded`.

## [1.0.2-beta.3] and earlier - 2026-10-03

### Changed — purchase recording (store-evidence ledger, PR-D1)
- **BREAKING**: purchases are recorded by posting store evidence to `record-store-evidence`
  through a durable evidence recorder. `PurchaseQueue`, `ReceiptProcessor`, `BackoffPolicy` and
  `APIClient.postReceipt` are removed; receipts an older SDK left queued are migrated once.
- **BREAKING**: a purchase BillDog refused to record is `PurchaseResult.failed`
  (`purchaseOwnerConflict` or `receiptValidationError`), never a success. `PurchaseError.projectDisabled`
  and `.notEligibleForTrial` are removed; `.recordingRefused(code:message:)` is new.
- **BREAKING**: `recordPurchase(_:)` returns a `PurchaseRecording`; overloads for
  `Product.PurchaseResult` and `StoreEvidence` are new.
- BillDog finishes transactions only under its own controller with `finishTransactions = true`,
  and only after the server says so. With a host controller it never finishes a transaction.
- StoreKit observation (listener, unfinished drain, sweep) starts in `configure()`, not at
  `BillDog.shared` creation. A host controller's purchase is recorded from StoreKit-derived evidence.
- The `appAccountToken` is the customer's issued store-account token (`storeAccountToken`), and
  promotional-offer signatures use exactly that token.
- `syncStorePurchases()` is the non-prompting sweep; `syncPurchases()` is its deprecated alias
  and no longer calls `AppStore.sync()`. `restorePurchases()` calls it on the internal controller only.
- New: `purchaseRecordingIssues`, `BillDogDelegate.onPurchaseRecordingIssue(_:)`,
  `observePurchaseResult(…, evidence:)`, and the `BillDogStoreObserver` module (in both products).

### Changed — host controllers, StoreKit 1 hosts, BillDogEng, adapters (PR-D2)
- `PurchaseControllerProtocol` gains `purchase(request:) -> PurchaseOutcome`, `restore() -> RestoreOutcome`,
  `capabilities` and `storeKitVersion` (all defaulted). Every purchase entry point — including
  `purchase(params:)` and `purchaseConsumable` — now goes through the configured controller; a
  request needing an undeclared capability (quantity, win-back) fails with a typed error.
- Hosts that purchase with StoreKit 1 (or do not declare `storeKitVersion`) get an observe-only
  StoreKit 1 observer: it records their transactions and never finishes them. Under a host,
  BillDog takes no App Store promo intents. `BillDogConfig.hostStoreKitVersion` is new.
- **BillDogEng** records the StoreKit purchases the app makes: `BillDogEngSDK.recordPurchase`,
  `syncStorePurchases`, `purchaseRecordingIssues`, `storeAccountToken`.
- **BREAKING**: `BillDogPurchaseAdapter` is `setIdentity` + `attach(_ host:)`; `getEntitlements`,
  `onEntitlementsChange` and `removeEntitlementsListener` are removed — BillDog never accepts
  vendor entitlements. The RevenueCat adapter returns store evidence and forwards RevenueCat's
  non-subscription purchases.

### Changed
- **BREAKING**: Simplified configuration structure - removed `configMode` concept
- `MultiPaywallConfig` now uses single `configuration` dictionary property
- Removed `configMode`, `configurations` (plural) properties
- Updated `resolveConfiguration()` to work without mode checks
- Simplified `fromAPIResponse()` to parse unified configuration structure
- All paywalls now use consistent device-keyed configuration format

### Added
- Initial public release
- SwiftUI paywall rendering
- AI-generated paywall support
- Native component library
- Variable substitution
- Theme customization
- A/B testing support
- Real-time analytics tracking
- Multi-language localization
- Dynamic remote updates
- Advanced Caching System with PaywallCacheManager
- GZIP compression (60% storage reduction)
- Multi-level caching (memory + UserDefaults + FileManager)
- Intelligent prefetching based on access patterns
- Real-time cache analytics
- Background version checking
- Offline-first architecture
- PaywallFetcher for cache-first fetching

### Component Support
- Text components with custom styling
- Image components with async loading
- Button components with actions
- Stack layouts (vertical/horizontal)
- Package subscription cards
- Feature lists with checkmarks
- Price displays with formatting
- Badges and labels
- Dividers and spacers
- Icon components (SF Symbols)
- Video components

### API Features
- `PaywallView` - Main rendering component
- `PaywallConfiguration` - Configuration model
- `BillDogAPI` - API client
- `PaywallViewModel` - State management
- Async/await support
- Error handling
- Loading states

## [1.0.0-beta.1] - 2026-06-16

### Added
- First stable release
- Complete documentation
- Example application
- Unit test coverage
- CI/CD workflows

## Future Roadmap

### Planned for 1.1.0
- [ ] Animation customization
- [ ] More component types
- [ ] Enhanced analytics

### Planned for 1.2.0
- [ ] watchOS support
- [ ] tvOS support
- [ ] visionOS support
- [ ] Widget extensions
- [ ] Live Activities

---

[Unreleased]: https://github.com/billdogai/billdog-ios-spm/compare/v1.0.0-beta.1...HEAD
[1.0.0-beta.1]: https://github.com/billdogai/billdog-ios-spm/releases/tag/v1.0.0-beta.1
