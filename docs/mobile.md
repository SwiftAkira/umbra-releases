# Umbra on your phone

Umbra runs on Android and on iPhone. On Android you download the app and install it. On iPhone
there is no App Store version yet, so installing takes an Apple developer account: read
[the iPhone section](#sideloading-on-ios-read-this-first) before you plan around it.

Either way, set up your [server](server-setup.md) first: the app needs the links it prints.

## Android

### Installing the APK

1. On your phone, download [`Umbra-Android.apk`](https://github.com/SwiftAkira/umbra-releases/releases/latest/download/Umbra-Android.apk)
   from the latest release.
2. Tap the `.apk`. Allow **Install unknown apps** for your browser or Files app, then **Install**.
   If Play Protect warns about an unknown developer, tap **Install anyway**.
3. Open Umbra, add your server, connect, and tap **OK** on Android's VPN permission prompt.

### Updates

Umbra updates itself. It checks for a new version every few hours (through the VPN while you're
connected, so it also works where GitHub is blocked), downloads it on Wi-Fi, and installs it
while you're not connected. Settings → **Check now** looks straight away. Android asks you to
allow the first update; later ones install quietly on Android 12 and newer.

### Good to know

- The first connect shows Android's **"Connection request"** dialog. That's the system VPN
  permission. If you tap *Cancel*, the app shows "VPN permission was declined": connect again
  and tap *OK*.
- **Always-on VPN** works: *Settings → Network → VPN → Umbra → ⚙ → Always-on*. Umbra then
  starts by itself with the server it used last.
- On Android 13 and newer, allow notifications to see the "Protected" notification with its
  *Disconnect* button. The VPN works either way.
- **Apps that skip the VPN** (Settings → Expert mode → *Apps that skip the VPN*): the apps you
  pick connect as if Umbra were off, which helps payment and banking apps that won't work while
  a VPN is on. Keep your browser on the VPN. With Android's *Block connections without VPN* on,
  the apps you picked can't connect at all. In China, set *Private DNS* (in Android's network
  settings) to *Automatic*: a provider such as dns.google is blocked there, and the apps you
  picked couldn't look anything up. Some phones (Xiaomi, for one) only show Umbra the list of
  apps once you allow it in Umbra's app settings.

## iPhone and iPad

### Sideloading on iOS: read this first

Every release includes [`Umbra-iOS-unsigned.ipa`](https://github.com/SwiftAkira/umbra-releases/releases/latest/download/Umbra-iOS-unsigned.ipa).
It can't be installed as it is: iOS only runs apps that are signed, and a VPN app needs Apple's
`packet-tunnel-provider` entitlement on top. **Free Apple IDs can't sign that.** This rules out
AltStore and SideStore with a free account. Your options:

| Option | Cost | Notes |
| --- | --- | --- |
| **Paid Apple Developer account**: sign the `.ipa` yourself | $99/year | Recommended. Sign it for development or ad hoc and install it on up to 100 registered devices per year. A development build stops working after a year and needs signing again. |
| AltStore / SideStore **with a paid account** | $99/year | Works, because the entitlement comes from your paid team. |
| **TrollStore** | free | Only on the iOS versions TrollStore supports. It installs permanently and ignores entitlement limits. |

When you sign it, both parts need signing with your own identifiers: the app, and the
`PacketTunnel` extension inside it, each with a profile that includes the Network Extensions
capability (Packet Tunnel).

### Good to know

- On the first connect, iOS asks **"Umbra would like to add VPN configurations"**. Tap *Allow*
  and enter your passcode. After that Umbra shows up in *Settings → VPN*.
- iOS gives a VPN very little memory. If the connection drops right after connecting, turn off
  **Block ads** in Umbra's settings: the ads list is the largest thing it loads.
- An app you signed yourself doesn't update itself: install the new `.ipa` the same way.

## Then

Open Umbra → **Add a server** → paste the links your server printed (or scan its QR code) →
tap the big button. Do this **before** you travel, and test once on mobile data, not your home
Wi-Fi.

Something not working? The [server guide](server-setup.md) has the common problems and their
fixes.
