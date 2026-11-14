# Building the mobile apps (Android & iOS)

The phone apps use the same React UI as desktop. The VPN part is native:

```
React UI ──invoke──▶ tauri-plugin-vpn (Rust)
                        │
          ┌─────────────┴──────────────┐
     Android (Kotlin)              iOS (Swift)
     VpnPlugin ─▶ UmbraVpnService     VpnPlugin ─▶ PacketTunnel extension
                     │                               │
               xraybridge.aar                XrayBridge.xcframework
                (Xray-core, Go)                (Xray-core, Go)
```

- **Android**: `UmbraVpnService` is a `VpnService`. It creates the TUN interface and hands its
  file descriptor to Xray. Xray's own sockets are exempted with `VpnService.protect()`.
- **iOS**: Apple only allows VPNs inside a **Network Extension** (`PacketTunnel`). It is a
  separate process that iOS limits to about **50 MB of memory**. The app controls it through
  `NETunnelProviderManager` and asks it for stats with `sendProviderMessage`.
- Both embed Xray-core **v26.10.31** through the Go wrapper in
  [`apps/client/native/xraybridge`](../apps/client/native/xraybridge).

---

## 0. Prerequisites

| Tool | Android | iOS |
| --- | :---: | :---: |
| Node 22 + pnpm | ✅ | ✅ |
| Rust (`rustup`) | ✅ | ✅ |
| Go 1.27+ (or Go 1.24+ with `GOTOOLCHAIN=auto`) | ✅ | ✅ |
| Android Studio with SDK 36, NDK (any recent), JDK 17 | ✅ | |
| A Mac with Xcode 16+, XcodeGen (`brew install xcodegen`) | | ✅ |
| **Paid** Apple Developer account (see [Sideloading on iOS](#sideloading-on-ios-read-this-first)) | | ✅ |

Rust targets:

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android i686-linux-android
rustup target add aarch64-apple-ios aarch64-apple-ios-sim x86_64-apple-ios
```

Android environment (add to your shell profile):

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"          # macOS; ~/Android/Sdk on Linux
export NDK_HOME="$ANDROID_HOME/ndk/$(ls "$ANDROID_HOME/ndk" | sort -V | tail -1)"
export ANDROID_NDK_HOME="$NDK_HOME"
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"   # macOS
```

From the repo root, run once:

```bash
pnpm install
pnpm fetch-core      # downloads Xray + geoip.dat / geosite.dat
```

`fetch-core` puts the geo files in `apps/client/src-tauri/resources/core/` (desktop + iOS)
and in `apps/client/tauri-plugin-vpn/android/src/main/assets/xray/` (Android).

---

## 1. Android

### 1.1 Build the Xray bridge

```bash
cd apps/client/native/xraybridge
./build-android.sh
```

This produces `tauri-plugin-vpn/android/libs/xraybridge.aar`. The script also unpacks it
into `libs/xraybridge.jar` and `src/main/jniLibs/<abi>/libgojni.so`, because an Android library
module can't depend on a local `.aar` directly.

### 1.2 Generate the Android project (first time only)

```bash
cd apps/client
pnpm tauri android init
node scripts/apply-mobile-icons.mjs android   # Umbra's adaptive + themed icon
```

### 1.3 Run on a phone

Enable **Developer options → USB debugging** on the phone, plug it in, then:

```bash
pnpm tauri android dev
```

### 1.4 Build an APK to sideload

1. Create a signing key **once** and keep it safe. You need the same key for every update:

   ```bash
   keytool -genkey -v -keystore ~/umbra-release.jks -keyalg RSA -keysize 2048 \
           -validity 10000 -alias umbra
   ```

2. Create `apps/client/src-tauri/gen/android/keystore.properties`. Don't commit it; it's gitignored:

   ```properties
   storeFile=/Users/you/umbra-release.jks
   storePassword=…
   keyAlias=umbra
   password=…
   ```

   Then follow Tauri's ["Android code signing"](https://v2.tauri.app/distribute/sign/android/)
   page to load it in `gen/android/app/build.gradle.kts`. It's a five-line `signingConfigs` block.

3. Build:

   ```bash
   pnpm tauri android build --apk --target aarch64
   ```

   The APK is in `src-tauri/gen/android/app/build/outputs/apk/universal/release/`.

4. Send the APK to the phone (AirDrop, Telegram, a USB cable…), open it, and allow
   "Install unknown apps" for whichever app you opened it from.

### Installing the APK

1. On your phone, download [`Umbra-Android.apk`](https://github.com/SwiftAkira/umbra-releases/releases/latest/download/Umbra-Android.apk)
   from the latest release. (For the newest build, use the **umbra-android** artifact of the latest
   *Build apps* run instead; artifacts arrive as a `.zip`, so extract it first.)
2. Tap the `.apk`. Allow **Install unknown apps** for your browser or Files app, then **Install**.
   If Play Protect warns about an unknown developer, tap **Install anyway**.
3. Open Umbra, add your server, connect, and tap **OK** on Android's VPN permission prompt.

### Android signing

CI builds an optimised release APK and signs it. Android only installs an update over an
existing app if both are signed with the **same key**, so give CI a permanent key once:

1. Create a key (keep the `.jks` file and passwords somewhere safe, like a password manager):

   ```bash
   keytool -genkeypair -keystore umbra-release.jks -alias umbra -keyalg RSA -keysize 4096 \
           -validity 10000 -dname "CN=Umbra"
   base64 -i umbra-release.jks | tr -d '\n'   # macOS (on Linux: base64 -w0 umbra-release.jks)
   ```

2. In GitHub: **Settings → Secrets and variables → Actions → New repository secret**, add:

   | Name | Value |
   | --- | --- |
   | `ANDROID_KEYSTORE_BASE64` | the base64 output from step 1 |
   | `ANDROID_KEYSTORE_PASSWORD` | the keystore password |
   | `ANDROID_KEY_ALIAS` | `umbra` |
   | `ANDROID_KEY_PASSWORD` | the key password (same as the keystore password for modern keystores) |

Without these secrets CI still produces a working APK, signed with a throwaway key, but each
build would need the old one uninstalled first.

### 1.5 Android notes

- The first connect shows Android's **"Connection request"** dialog. That's the system VPN
  permission. If someone taps *Cancel*, the app shows "VPN permission was declined".
- **Always-on VPN** works: *Settings → Network → VPN → umbra → ⚙ → Always-on*. The service
  restarts with the last config it used.
- On Android 13+, allow notifications to see the "Protected" notification with its
  *Disconnect* button. The VPN works either way.
- Logs: `adb logcat -s umbra GoLog`.

---

## 2. iOS

### Sideloading on iOS: read this first

A VPN app on iOS **must** ship a Network Extension, and that needs Apple's
`packet-tunnel-provider` entitlement. **Free Apple IDs can't sign it.** That rules out
AltStore and SideStore with a free account and Xcode's "Personal Team". Your options:

| Option | Cost | Notes |
| --- | --- | --- |
| **Paid Apple Developer account**, development or ad-hoc signing | $99/year | Recommended. Install from Xcode or as an ad-hoc `.ipa` on up to 100 registered devices per year. Development builds expire after 1 year. |
| AltStore / SideStore **with a paid account** | $99/year | Works, because the entitlement comes from your paid team. |
| **TrollStore** | free | Only on the iOS versions TrollStore supports. It installs permanently and ignores entitlement limits. |
| TestFlight | $99/year | Possible, but needs App Store review for external testers. |

### 2.1 Build the Xray bridge

```bash
cd apps/client/native/xraybridge
./build-ios.sh        # → tauri-plugin-vpn/ios/Frameworks/XrayBridge.xcframework
```

### 2.2 Generate the Xcode project (first time only)

```bash
cd apps/client
pnpm tauri ios init
node scripts/apply-mobile-icons.mjs ios   # light, dark and tinted app icon
```

This creates `src-tauri/gen/apple/` with an XcodeGen `project.yml`.

### 2.3 Add the PacketTunnel extension

1. Open `src-tauri/gen/apple/project.yml` and merge in
   [`tauri-plugin-vpn/ios/PacketTunnel/project-extension.yml`](../apps/client/tauri-plugin-vpn/ios/PacketTunnel/project-extension.yml):
   - add the whole `PacketTunnel:` target under `targets:`
   - add the `entitlements` and the two `dependencies` lines to your existing app target
     (for example `Umbra_iOS`)
   - replace `io.github.swiftakira.umbra` with the `identifier` from `src-tauri/tauri.conf.json`, and
     `YOUR_TEAM_ID` with your team id (find it at developer.apple.com → Membership)
2. Regenerate the project:

   ```bash
   cd src-tauri/gen/apple && xcodegen
   ```

3. Open `src-tauri/gen/apple/*.xcodeproj` in Xcode and check **Signing & Capabilities** for
   **both** targets: same Team, and *Network Extensions → Packet Tunnel* ticked. Xcode
   registers the App IDs for you.

The extension's bundle id **must** be `<app identifier>.PacketTunnel`, because the app looks
the extension up by that name.

### 2.4 Run / build

```bash
pnpm tauri ios dev --open      # pick your iPhone in Xcode and press ▶
pnpm tauri ios build           # produces an .ipa (export method from Xcode settings)
```

Network Extensions **don't run in the iOS Simulator**. Test on a real device.

### 2.5 iOS notes

- On the first connect, iOS asks **"Umbra would like to add VPN configurations"**. Tap
  *Allow* and enter the passcode. After that the profile shows up in *Settings → VPN*.
- **Memory**: the extension calls `XraybridgeSetMemoryLimit(40)` to stay under the ~50 MB
  limit. The full `geosite.dat` (10+ MB) is the biggest cost when it loads. If the tunnel gets
  killed right after connecting:
  - use trimmed geo files that only contain what the config uses (`geosite:cn`,
    `geosite:category-ads-all`, `geoip:cn`, `geoip:private`). For example, build them with
    [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) or use
    Loyalsoldier's smaller `cn` files, or
  - turn off **Block ads** in Settings, which skips the large ads list.
- Logs: in Xcode, *Debug → Attach to Process → PacketTunnel*, or Console.app with the
  filter `subsystem:io.github.swiftakira.umbra.tunnel`.

---

## 3. How the pieces talk (for contributors)

The plugin commands are the same on Android, iOS and desktop:

| Command | Args | Returns |
| --- | --- | --- |
| `capabilities` | – | `{ platform, mobile, modes: ["tun"], coreVersion }` |
| `connect` | `{ config, mode, socksPort, httpPort, metricsPort, sessionName }` | `{}` once the tunnel is up |
| `disconnect` | – | `{}` |
| `status` | – | `{ state: "disconnected" \| "connecting" \| "connected" \| "disconnecting" \| "error", error?, since? }` |
| `metrics` | – | `{ json: string \| null }`, the `/debug/vars` subset (`stats.outbound.<tag>.{uplink,downlink}`, `observatory`) |
| `measureDelay` | `{ url, timeoutMs }` | `{ delayMs }` (`-1` on failure), through the tunnel |
| `httpGet` | `{ url, timeoutMs, direct }` | `{ status, body }`; direct = bypass the tunnel |
| `tcpPing` | `{ host, port, timeoutMs }` | `{ delayMs }`, a plain TCP handshake outside the tunnel |
| `logs` | – | `{ lines: string[] }` |

The tunnel interface uses `172.19.0.1/30` and `fdfe:dcba:9876::1/126`, with the virtual DNS
server `172.19.0.2`. Xray hijacks every port-53 packet entering the TUN (the `dns-out` rule
in the generated config), so DNS never leaks to the local network, where it may be poisoned.

Go bridge tests (they run a real Xray instance):

```bash
cd apps/client/native/xraybridge && go test ./...
```
