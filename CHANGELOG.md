# Changelog

What changed in each Umbra release. Versions follow [semantic versioning](https://semver.org).

## [0.1.7] - 2026-12-19

**A fresh engine for the winter, and your say in what goes through the VPN.** A newer Xray that greets websites like today's Chrome, cover websites that draw less attention, websites you keep direct or always protected and (on Android) apps that skip the VPN, and tidying up after the move.

### Getting through

- **Xray-core 26.11.9** in the server and every app. Connections now introduce themselves like Chrome 155, the current version, instead of Chrome 133 from early 2025, which no up-to-date browser sends any more
- **The server no longer leaves Stealth and Stealth+ hanging** when its cover website stops answering partway through the check it makes at startup (fixed in Xray 26.11.9)
- **No more Microsoft cover websites.** Xray warns that a server posing as Microsoft or Apple is more likely to get blocked. New servers pick from Samsung, NVIDIA, AMD, Cisco, Oracle and IBM; for one set up earlier, see below

### Apps

- **Choose what skips the VPN** (Settings → Expert mode, under *What goes through the VPN*). **Your own websites:** sites that always go direct, or always through the VPN, whatever Smart routing would do with them (paste a link or a name; each covers its subdomains, and a site inside one on the other list wins). Sites you keep with the VPN are also looked up only through it. **Apps that skip the VPN** on Android: they connect as if Umbra were off, which helps payment and banking apps that won't work while a VPN is on; the Chinese apps on your phone are suggested. Smart routing still sends Chinese apps and sites direct by itself, and everything else, like YouTube, through the VPN
- **Umbra now notices when your server stops answering, with Smart routing on.** Its connection check used a Google address that's on China's routing list, so the check went direct: in China, Umbra could say *Protected* while your server was off or blocked. It now checks through the VPN
- On Android, **Back closes the panel that's open** instead of sending Umbra to the background with it still open
- Settings (Expert mode) shows **License** where it said "Source code", and opens the license. Umbra is free for personal use; its code isn't public
- The China routing lists come from a release that was checked: the newest one stopped sending China downloads of Apple's App Store, Steam and similar services direct, so they would have gone the long way round through your server

### Server

- **`sudo umbra update` brings a new Xray in one go.** Before, the first run only updated the `umbra` tool and a second run installed the new Xray. It also refuses to go back to an older version of the tool (and its older Xray) unless you ask for it, and says what it installed
- **`sudo umbra cover`** picks another cover website (or `sudo umbra cover www.example.com` for one of your choice, if it passes the same checks as at install). The links change: on every device, remove the server in the app, then paste the new links (pasted over the old ones, the app skips them as copies)
- `sudo umbra doctor` tells you when your cover website is one Xray warns about, and when the installed Xray isn't the one the tool comes with
- After `sudo umbra hop on`, the `umbra` tool says to remove the server in the app before pasting its links again: the app took Turbo Hop for a copy of Turbo and skipped it
- The guide links in the `umbra` tool, and the one it shows when your server sits behind a router, open the setup guide on the website

### If you're on an older version

- **Servers on 0.1.6 or older:** update once with `curl -fsSL https://swiftakira.github.io/umbra/install.sh | sudo bash -s -- update`. It keeps your server's settings and your links, and from then on `sudo umbra update` works by itself (servers set up before 0.1.6 looked for updates at an address that no longer exists). On 0.1.6, `sudo umbra update` run twice does the same. Then run `sudo umbra doctor`, and `sudo umbra cover` if it says so
- **Apps on 0.1.5 or older** look for updates at an address that no longer exists, so they won't offer this one. Install the current version once from the website; from then on Umbra updates itself again

## [0.1.6] - 2026-11-14

**A safety update, and a simpler app.** Please update: this version closes a hole in how the app read server links.

### Safer

- **Server links can no longer reach into your device.** A link, or a subscription that refreshes by itself, could carry extra settings that made the VPN core write files on your computer, and in whole-device mode the core runs with administrator rights. Links are now stripped of everything that touches the device rather than the connection, and on macOS, Windows and Linux the app checks every configuration once more before it runs. If you ever added a link from someone you don't know, update first
- **Whole-device mode on Mac and Linux** no longer keeps anything in the app's folder that another program could swap while the password prompt is open
- The app's own web requests stop reading after 1 MB, follow only a few redirects, and never from a secure address to a plain one
- The app's window can't be steered away to a web page

### Apps

- **Simple by default.** Home shows the eclipse, whether you're protected, where websites see you, and your location. Three tabs: Home, Locations, Settings, with one row per location. **Expert mode** (Settings, at the bottom) brings back the protocols, milliseconds, charts, Usage and every setting
- Square flags, instead of cropped ones

### Server

- **Relay: a way in for when your server's address gets blocked.** `sudo umbra cdn on relay.example.com` adds a connection that goes through Cloudflare instead of straight to your server; it prints one more link, **Relay**. Slower from China, but it's there when nothing else is. You need a domain on Cloudflare ([guide](https://github.com/SwiftAkira/umbra-releases/blob/main/docs/server-setup.md#extra-a-relay-through-cloudflare-for-when-your-address-gets-blocked)). Its port only answers Cloudflare, and stays shut if anything goes wrong while setting that up
- **A new install address:** `curl -fsSL https://swiftakira.github.io/umbra/install.sh | sudo bash`. On a server you set up earlier, run it once: `umbra update` then uses the new address too, and your settings and links stay as they are
- The installer only accepts the exact Xray download it expects (its checksum is written into the installer), and checks its own download for completeness
- `umbra address` refuses anything that isn't an address or a domain name

### Under the hood

- Downloads and updates move to [their own page](https://github.com/SwiftAkira/umbra-releases/releases). This version finds its next update there by itself; older versions need this one installed first
- Only builds from the release branches are signed as Umbra, and the tools the builds use are pinned to exact versions

## 0.1.5 - 2026-11-12

**This is the last version you install by hand.** From here on, Umbra updates itself on your computer and on Android.

### Getting through

- **Port hopping fits on a FRITZ!Box:** `sudo umbra hop on` now uses UDP **20000–20255** (256 ports). A FRITZ!Box refuses to forward a range wider than 256 ports, so the old 20000–20999 couldn't be set up on one. Servers that already have hopping on keep their range; to switch, forward UDP 20000–20255 and run `sudo umbra hop on 20000-20255`, then re-add the links

### Apps

- **Umbra keeps itself up to date** on macOS, Windows and Linux, like Wave: it checks for new versions in the background, downloads them quietly, then shows **Update ready** in the sidebar. Click it to restart into the new version (if you were connected, Umbra reconnects by itself), or let it install when you quit. Switch it off under *Settings → About*. Updates are signed, and the app only accepts ones signed with the project's key
- **The Android app updates itself too,** like Wave's: it downloads new versions on Wi-Fi, checks them against the release's checksum, and installs them a few minutes after you leave Umbra. Installing restarts the app, so it **never happens while you're connected**; tap **Update ready** above the tabs to install right away (Umbra disconnects for it, and the VPN comes back by itself afterwards). Android asks once to allow Umbra to install apps
- Settings shows the app's real version (it said 0.1.0 in every release)
- **Latency shows the real round trip.** The check every 15 seconds now reuses one connection through your server instead of setting up a new one each time, which also timed the connection setup and, on a phone, waking the mobile radio. On 5G it read about 600 ms where the real round trip was about 40 ms
- **Steadier speeds:** download and upload are now averaged over a few seconds, so streaming video (which downloads in bursts) no longer flips between tens of MB/s and a few KB/s. The live traffic graph still shows every second

## 0.1.4 - 2026-11-07

### Apps

- **A new home screen: the eclipse.** The power button is gone. Unprotected, the sun stands in the open; slide the moon across it (or just tap) and it becomes a total eclipse, because now you're in the *umbra*, the shadow's dark core. The corona around the moon grows and brightens with your live traffic, sparkles with uploads, and sputters red if your server stops answering. Light haptic ticks follow the moon as you slide it
- **The three things you want to know, at a glance:** whether you're protected, *where websites see you* (your real city when you're not, your server's when you are), and which server and disguise you're on, with its latency
- **Calmer when you're off:** no more cards full of zeros. Live speeds and time protected appear when you connect; the traffic graph, session and today's totals, and your address sit below as details
- **First run takes one tap:** "Paste server links" adds your servers straight from the clipboard
- The Home tab's icon is a tiny eclipse that follows your connection

### Website

- The live demo on the home page is the new eclipse too: slide the moon across, or tap
- New app screenshots and demo animation

## 0.1.3 - 2026-11-07

### Getting through

- **Port hopping for Turbo:** `sudo umbra hop on` makes Turbo also answer on UDP 20000–20999 and adds a fourth link, **Turbo Hop**, that jumps to a new port every 10–30 seconds, so blocking one port (as in the late-October 2026 wave) doesn't stop it. It needs one more router rule, so it's off until you turn it on; plain Turbo on 443 stays as a backup
- **Stealth+ is harder to single out:** the app now multiplexes many connections over a few HTTP/2 connections and retires each one after a random 5–45 minutes, so there's no single long, heavy flow. Works with every existing server; no new links needed
- Links with a port range (`mport`) now really hop. Before, the app passed the range to Xray in an old format that Xray 26.10.31 quietly ignored

### Apps

- **Clearer help when macOS says "Umbra Not Opened":** the Mac installer window, the website, the README and the release notes now walk you through opening it (Done → Privacy & Security → Open Anyway), with a Terminal one-liner as an alternative

### Website

- **A step-by-step server setup page** at [swiftakira.github.io/umbra/setup](https://swiftakira.github.io/umbra/setup/): pick a laptop, a Raspberry Pi or a cloud server, type your username and server address once, and every command on the page is filled in for you. The router step shows the exact menus and field names for FRITZ!Box, TP-Link, ASUS, NETGEAR, Ziggo and KPN (the written guide has them too). Tick off steps as you go (it remembers where you were), with a fix-it list for when something doesn't work

### Server

- `umbra doctor` now really detects CGNAT (it looks at the first hops of a trace; before, it could never see it)
- After `umbra address auto`, it reminds you that other devices need their new links too, and says so clearly if it can't find your public IP
- The setup guide matches what the installer and the app actually say, and covers cloud firewalls, keeping a laptop awake with the lid closed, and what "Server not answering" means

### Under the hood

- Mac builds no longer fail at random: the Liquid Glass icon is compiled once, with retries, instead of a second time inside the app packager, where Apple's icon tool sometimes crashed

## 0.1.2 - 2026-11-07

### Apps

- **Tells you when your server isn't answering:** instead of showing "Protected" while nothing gets through (the server is off, or the Wi-Fi won't let your device reach it), Umbra now says "Server not answering", tells you what to check, and switches back by itself once the server answers

### Server

- The installer no longer shows a false "Something went wrong" message right after downloading Xray

## 0.1.1 - 2026-11-07

### Apps

- **Snappier screens:** switching between Home, Servers, Usage and Settings is now near-instant, and each screen develops in through Umbra's dither pattern instead of fading and blurring
- **Haptics on iPhone and Android:** a light tick for tabs, toggles and choices, a firmer tap on the connect button, and a buzz when you connect or something fails (switch it off in Settings)
- **Proper app icons everywhere:** Android no longer shows a placeholder icon and supports themed icons (Android 13+); iPhone gets light, dark and tinted icons; macOS 26 gets a Liquid Glass icon
- **A real Mac installer:** the DMG opens to a dithered Umbra window with an arrow into Applications and a tip for the first launch
- **No scrollbar on phones:** it took up space and pushed the layout off-centre

### Under the hood

- Builds that are already outdated get cancelled when a branch gets a newer push, so the latest code is built first

## 0.1.0 - 2026-11-07

The first release: your own private VPN, built to get through the Great Firewall.

### Server

- One command installs everything on Ubuntu, Debian or Raspberry Pi OS and prints your links with a QR code
- Three ways in on one port: **Stealth** (VLESS + REALITY + Vision), **Stealth+** (XHTTP over REALITY) and **Turbo** (Hysteria2 + Salamander over UDP)
- The `umbra` tool adds and removes devices, shares links, explains problems (`umbra doctor`), updates and repairs
- Refuses connections to your home network, Chinese IPs and BitTorrent out of the box

### Apps

- macOS, Windows, Linux and Android, plus an unsigned iOS build for your own developer account
- **Automatic** mode uses the fastest server that works and moves traffic over if one gets blocked
- Smart routing for China: WeChat, Alipay and Taobao go direct, and DNS can't be poisoned or leaked
- Live download and upload speeds, a 90-second traffic graph, latency, usage per session, day and month, and the location websites see
- On desktop, protect just apps and browsers (system proxy) or the whole device
- Four calm accent colours, and a switch that hides your IP for screenshots

### Under the hood

- Xray-core 26.10.31 in the server and every app
- Every app is built and tested on every push; the Android app is signed with a permanent key, so updates install over it

[0.1.7]: https://github.com/SwiftAkira/umbra-releases/releases/tag/v0.1.7
[0.1.6]: https://github.com/SwiftAkira/umbra-releases/releases/tag/v0.1.6
