# Palbase for iOS and macOS

The iOS and macOS SDK of [Palbase](https://palbase.studio), distributed as binary XCFrameworks.

## Install

Swift Package Manager — in Xcode, *File → Add Package Dependencies…* with `https://github.com/palgroup/palbase-swift`, or in a `Package.swift`:

```swift
.package(url: "https://github.com/palgroup/palbase-swift", from: "0.64.0")
```

Link `Palbase` and the products the app uses:

| Product | What it is |
|---|---|
| `Palbase` | The project's address and key, the transport, the signed-in user's session, the realtime socket, consent, auth |
| `PalbaseFlags` | Remote Config values and live feature flags via `pb.config` |
| `PalbaseAnalytics` | Events, screens, the person's properties and the app's own events, as the person allowed |
| `PalbaseRealtime` | Channels, presence, rooms |
| `PalbaseNotify` | Push: this install's token, preferences, topics, how each push went |
| `PalbaseNotificationService` | The app's notification service extension: each push reported delivered, its picture shown |
| `PalbaseStorage` | Files: uploads and downloads with URLs the backend signs |
| `PalbaseBilling` | In-App Purchases: StoreKit 2, entitlements, offers, coupons, and cross-store customer state |
| `PalbasePalPay` | PalPay: orders and subscriptions paid on the web, StoreKit 2 purchases, credits and access in Swift Observation |
| `PalbasePayments` | Core real-money payments: PaymentIntents, 3DS/checkout `NextAction`, BIN installments, saved cards |
| `PalbaseWallet` | A customer's closed-loop wallets: `pb.wallet` — live balances, top-ups, single-use QR spend tokens |
| `PalbaseCommerce` | Storefront & marketplace commerce client: catalog, listings, Buy Box, carts, checkout, orders, returns & seller portal |
| `PalbaseSupport` | [Customer support](https://palbase.studio/docs/ios/support) with ticket forms, attachments, shared conversations and handoff to staff |
| `PalbaseMessaging` | The signed-in person's conversations — direct ones and groups — kept on the device and live, files encrypted on the device |
| `PalbaseMessagingNotificationService` | The notification service extension of an app with messaging: a message's push downloads it to the device |
| `PalbaseUI` | The screens a project designs — paywalls, in-app messages, inbox cards — drawn natively in SwiftUI (includes the optional PalPay `PurchaseScreenView`) |
| `PalbaseBillingUI` | The paywall the project publishes, drawn natively in SwiftUI |
| `PalbasePaymentsUI` | Drop-in SwiftUI payments UI: `PaymentSheet` and `SavedCardsView` (PCI-DSS SAQ-A) |
| `PalbaseWalletUI` | Drop-in SwiftUI wallet UI: `WalletTopUpSheet` and `SpendQRView` |
| `PalbaseSimulators` | Drop-in SwiftUI simulators UI: `Simulator` (a device's live screen), `SimulatorPicker` and `SimulatorPackages` |
| `PalbaseSimulatorMac` | For a Mac app distributed outside the App Store: `SimulatorMac` opens a person's simulators, emulators and browsers on their own Mac |
| `PalbaseVideoUI` | A stored video's player in SwiftUI: `VideoView`, a `VideoFeed` of them, and videos kept on the device |
| `PalbaseNotifyUI` | The project's in-app campaigns shown over the app, and the person's inbox drawn ready, in SwiftUI |
| `PalbaseAds` | Ads in the app, given by Palbase: `AdBanner`, `AdNative` and `pb.ads.show(_:)` — a banner, an ad the app draws in its own look, a full-screen ad, an ad with a reward. For iOS; empty on macOS |
| `PalbaseDebug` | The in-app debug console's screens (`pb.debug.view`): every request, socket frame and log line, shown only to a user the project turns it on for |
| `Palbe` | What the client `palbase apps:sync` generates for the app's own backend compiles against |
| `PalbaseBridge` | What Palbase's Flutter and React Native packages reach the SDK through; a Swift app does not link it |
| `PalbaseMessagingBridge` | The same for `PalbaseMessaging`, for an app that takes their messaging package |
| `PalbaseNotifyBridge` | The same for `PalbaseNotify` and `PalbaseNotifyUI`, for an app that takes their notification package |
| `PalbasePalPayBridge` | The same for `PalbasePalPay` and `PalbaseUI`, for an app that takes their PalPay package |
| `PalbaseSupportBridge` | The same for `PalbaseSupport`, for an app that takes their support package |
| `PalbaseWalletBridge` | The same for `PalbaseWallet`, for an app that takes their wallet package |
| `PalbaseCommerceBridge` | The same for `PalbaseCommerce`, for an app that takes their commerce package |
| `PalbaseCallsBridge` | The same for `PalbaseCalls`, for an app that takes their calls package |
| `PalbaseVoiceBridge` | The same for `PalbaseVoice`, for an app that takes their voice package |
| `PalbaseVideoBridge` | The same for `PalbaseVideoUI`, for an app that takes their video package |
| `PalbaseAI` | Guardrailed AI templates (App Attest), streaming chats, live session mirroring & handoff, and voice transport control |
| `PalbaseVoice` | A chat's live voice over WebRTC (`PBVoice`), on iOS and macOS |
| `PalbaseCalls` | Voice and video calls, group huddles (`pb.calls.place(_:)`), screen sharing and `CallVideoView`, on iOS and macOS (CallKit and VoIP pushes on iOS) |

Every product above — including `PalbaseCalls` and `PalbaseVoice` — is distributed directly in `palbase-swift` with zero external SwiftPM dependencies. For an iOS **Broadcast Upload Extension** (whole-screen sharing in the background), link `PalbaseCallsBroadcast` from [palbase-swift-calls](https://github.com/palgroup/palbase-swift-calls) into the extension target alone.

### The debug console

Every app records from launch, on the device: the SDK's own requests and realtime frames (credentials masked before
anything is written), its modules' lines, and whatever the app adds — `pb.debug.log("cart is empty", level: .warning,
label: "checkout")` (the label is the category the console filters by), `pb.debug.session()` for its own `URLSession`
traffic, `pb.debug.record(...)` for anything else. `PalbaseDebug` shows it; the console stays empty until the project
turns it on for the signed-in user — `palbase remote:users:set <user> palbase.debug_console true` — so a build that
already shipped can open it for the one person reporting a bug:

```swift
import PalbaseDebug

if pb.debug.isEnabled {           // re-renders when the flag flips
    Button("Debug console") { showingConsole = true }
}
// …
.sheet(isPresented: $showingConsole) { pb.debug.view }
```

`palbase apps:sync` (the Palbase CLI) writes the app's environments and backend clients; [the iOS docs](https://palbase.studio/docs/ios/overview) show the setup and every product, and every page of Palbase's docs is indexed for AI assistants at [palbase.studio/llms.txt](https://palbase.studio/llms.txt).

### A Mac app, and a session the app keeps itself

Every product above — including `PalbaseCalls` and `PalbaseVoice` — builds for macOS 15 too. An app whose session is
already its own — shared with processes of its own under its own lock — hands the client a keeper instead of letting
it sign in: the client reads the session before its calls and asks the keeper to renew it, and never refreshes it,
stores it or signs out on its own.

```swift
struct Keeper: PalbaseSessionKeeper {
    func current() throws -> PalbaseKeptSession? { /* the session the app holds now */ }
    func renew(spent refreshToken: String) async throws -> PalbaseKeptSession { /* renewed under the app's lock */ }
}
let pb = PalbaseClient(configuration, sessionKeptBy: Keeper())
// After the app signs someone in or out:
await pb.auth.sessionChanged()
```

On a Mac, an app signed with an App ID (a provisioning profile) keeps the SDK's items in the data protection keychain,
in the configuration's keychain group when Keychain Sharing names it; one signed without an App ID keeps them in the
login keychain under a service of its own.

Requires iOS 18 or macOS 15, and Xcode 16 or newer.

## Remote Config and localized content

Link the `PalbaseFlags` product. Read `pb.config` directly in SwiftUI. The client supplies the session and preferred languages. Read the current value synchronously and let SwiftUI follow changes.

```swift
import Palbase
import PalbaseFlags
import SwiftUI

struct Welcome: View {
    let pb: PalbaseClient

    var body: some View {
        if pb.config.bool("home.enabled", default: true) {
            Text(verbatim: pb.config.content.text("home.title", default: "Home"))
            pb.config.content.image("home.hero")?.image
        }
    }
}
```

Bundle `palbase/remote.defaults.json` as a folder resource. For example, the following group freezes the same title, asset and parameter for a whole launch. Add `home_title` to the Xcode string catalog and `home_hero` to your asset catalog. For a per-call image language, bundle same-named localized files in the appropriate `.lproj` directories.

```json
{
  "schema": 1,
  "config": { "home.enabled": true },
  "content": {
    "home.title": { "type": "text", "resource": "home_title" },
    "home.hero": { "type": "image", "resource": "home_hero" }
  },
  "groups": { "home": { "activation": "next_launch", "keys": ["home.enabled", "home.title", "home.hero"] } }
}
```

For a live title and image, set `activation` to `live`. Use `try await pb.config.content.refresh(locale: "tr")` before reading a separate Turkish copy. Inspect `metadata("home.hero")` for the active and downloaded releases. Generate typed accessors with `palbase remote:content:types --language swift --defaults palbase/remote.defaults.json --file Sources/RemoteContent.swift`. Migrate deprecated `pb.flags` calls to `pb.config`.

## Licence

The Palbase SDK License — see `LICENSE`: free to use in your apps; the SDK is distributed compiled, and its source is
not part of it.
