# Set up your Umbra server

This guide takes you from "I have an old laptop" to "Instagram works in China" in about 30 minutes.
You don't need to be a developer. If you can copy and paste, you can do this.

> **The short version:** put Ubuntu on a computer that stays on, run **one command**, forward
> **one port** on your router, and paste the links it gives you into the Umbra app.
>
> Prefer clicking through it? The [interactive guide on the website](https://swiftakira.github.io/umbra/setup/)
> walks you through the same steps and fills in the commands for you.

---

## Contents

1. [Pick where your server lives](#1-pick-where-your-server-lives) (home vs. cloud)
2. [Install Ubuntu](#2-install-ubuntu)
3. [Run the installer](#3-run-the-installer)
4. [Open the door on your router](#4-open-the-door-on-your-router)
5. [Add it to the app](#5-add-it-to-the-app)
6. [Test it before you travel](#6-test-it-before-you-travel)
7. [If your home IP address changes](#7-if-your-home-ip-address-changes-dynamic-ip)
8. [Add family and friends](#8-add-family-and-friends)
9. [Keep it healthy](#9-keep-it-healthy)
10. [Troubleshooting](#10-troubleshooting)
11. [Staying under the radar](#11-staying-under-the-radar)

---

## 1. Pick where your server lives

Your server is the computer your phone talks to from China. Websites will think you are wherever it is.

### ⭐ Recommended: at home, on your own internet connection

China blocks proxy servers mostly by **IP address**, and it goes after the address ranges of
cloud and VPS providers first: those are well known and full of other VPN servers. In the
March 2026 blocking wave, blocked servers clustered on popular VPS providers
([details](anti-censorship.md#what-gets-servers-blocked)).

A **home (residential) internet connection** looks like an ordinary household. It's on no list of
"server" addresses, so it is **much less likely to get blocked**. Bonus: Instagram, banks and
streaming apps see a normal home connection from your country, not a data center.

**What about speed?** When you're in China, everything you download comes *up* from your home
connection, so your home **upload** speed is what counts, not the advertised download speed.

- **Fiber** (common across much of Europe and East Asia) is usually **symmetric**: a 1 Gbit/s plan
  uploads at 1 Gbit/s too. Your home line won't be the limit.
- **Cable and DSL** are usually **asymmetric**: upload is often only a tenth of download. That can
  be the bottleneck, so check yours at [speedtest.net](https://www.speedtest.net) and look at **Upload**.

| Home connection | Typical upload | What it feels like in China |
| --- | --- | --- |
| Fiber, symmetric (e.g. 1000/1000) | 300–1000 Mbit/s | Limited only by the route into China (see below) |
| Cable (e.g. 1000/100 or 500/40) | 40–100 Mbit/s | Great for social media and HD video |
| DSL / older plans (e.g. 50/10) | 5–10 Mbit/s | Messaging and browsing; video may buffer |

With a fast home line, the real limit is the **international link into China**. It gets congested
in the evenings (China time), so expect tens of Mbit/s at peak hours and much more off-peak, whatever
your plan. **Turbo** (Hysteria2) copes best with those congested links. Distance adds a little delay
(Europe → China is ~200–300 ms vs. ~50–100 ms from Japan), which you'll hardly notice on Instagram
or messaging.

**Home server checklist**

- [ ] A computer that can stay on 24/7. An old laptop, a mini PC or a **Raspberry Pi 4/5** all work.
  Use a wired (Ethernet) connection if you can.
- [ ] Your internet has a **public IP address** (most do; see [CGNAT](#cgnat-the-one-thing-that-can-stop-a-home-server)).
- [ ] You can log into your **router** (the password is often on a sticker on the router).

### Alternative: a cloud server (VPS)

A small Linux server from a cloud provider (~$5/month). It's faster to set up (no router step)
and often faster in China if it's in Tokyo, Seoul, Singapore or Hong Kong. But it's **more likely
to get blocked**, especially on popular, cheap VPS brands. If you go this way, pick a less popular
provider and expect that you may need to move to a new IP now and then. Choose **Ubuntu** when you
create it; the installer works the same. Many providers also have their own firewall in the web
dashboard (*Security group*, *Firewall*, *Security list*): open **TCP 443** and **UDP 443** there.

> **Best of both:** set up two servers (say, home + a friend's home, or home + VPS) and add both
> to the app. Automatic mode always uses whichever works best.

---

## 2. Install Ubuntu

Umbra's installer runs on **Ubuntu 22.04 or newer**, **Debian 11 or newer** and **Raspberry Pi OS**
(64-bit recommended), on any Intel/AMD or ARM computer. *(Skip this step on a cloud server: it
comes with Ubuntu.)*

**On a PC or laptop**

1. Download the latest **Ubuntu Server LTS** from [ubuntu.com/download/server](https://ubuntu.com/download/server).
2. Write it to a USB stick with [balenaEtcher](https://etcher.balena.io).
3. Plug the USB stick into the computer, turn it on and open its boot menu (usually by tapping
   **F12**, **F11**, **F10** or **Esc** right after power-on). Pick the USB stick and follow the installer.
   Ubuntu replaces whatever is on the computer, so copy off anything you want to keep first.
4. When it asks about SSH, tick **"Install OpenSSH server"**. That lets you control the server from
   your own laptop later.
5. Remember the **username** and **password** you choose.

**On a Raspberry Pi**

1. Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your laptop.
2. Choose your Pi model, then **Raspberry Pi OS Lite (64-bit)**, then your SD card.
3. When Imager offers to **customise** the OS (called *OS customisation* or *Edit settings*,
   depending on the version), set a username and password and **turn on SSH**.
4. Write the SD card, put it in the Pi, plug in Ethernet and power.

**Make it stay on**

- **Laptop:** keep it plugged in and stop it from sleeping when the lid is closed:

  ```bash
  sudo mkdir -p /etc/systemd/logind.conf.d
  printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
  sudo systemctl restart systemd-logind
  ```

- **Any PC:** look in its BIOS/UEFI settings for *Restore on AC power loss* (or *Power on after
  power failure*) and set it to **On**, so it starts by itself after a power cut. A Raspberry Pi
  always does this.

**Connect to it from your laptop** (recommended: copying and pasting is much easier). Open
*Terminal* (Mac) or *PowerShell* (Windows) on your laptop and type:

```bash
ssh yourname@<the server's local IP>
```

Type `yes` the first time, then your password (it stays invisible while you type). You can find the
local IP in your router's list of devices, or by typing `hostname -I` on the server itself (the
first number, e.g. `192.168.1.50`).

---

## 3. Run the installer

Copy this, paste it into the server's terminal and press Enter:

```bash
curl -fsSL https://swiftakira.github.io/umbra/install.sh | sudo bash
```

It asks for your password once, then two questions:

1. **A name for this server**: shown in the app, e.g. `Home` or `Amsterdam`. Enter keeps `Home`.
2. **An address**: just press Enter to use your public IP. (Got a domain name? Type it here.
   See [section 7](#7-if-your-home-ip-address-changes-dynamic-ip).)

About two minutes later you'll see **three links and a QR code**. That's your key to the server.

On a home server you'll also see this. It's expected, and it's the next step:

```
! This computer is behind a router. One more step on your router:
    forward TCP 443 and UDP 443 to 192.168.1.50
```

Write down that local IP (`192.168.1.50` here; yours will differ). You need it in step 4.

<details>
<summary>What the installer actually does (for the curious)</summary>

- Downloads [Xray-core](https://github.com/XTLS/Xray-core) (only the exact file whose SHA-256 is written in the installer) and installs it as a
  service called `umbra` that starts automatically.
- Creates fresh encryption keys that never leave your server, except inside your links.
- Picks a well-known "cover" website. To anyone watching, your connection looks like a visit to it.
- Sets up three ways in, all on port 443:
  - **Stealth**: VLESS + REALITY + XTLS Vision over TCP. The main one.
  - **Stealth+**: VLESS + XHTTP + REALITY on the same port. Real HTTP/2 traffic, a backup.
  - **Turbo**: Hysteria2 with Salamander obfuscation over UDP. Fast on bad networks, and it still
    works if TCP port 443 is disturbed.
- Blocks connections from the server to your home network (so a leaked link can't reach your
  other devices), to Chinese IPs, and BitTorrent.
- Turns on BBR (faster TCP) and opens port 443 in the local firewall if one is active.
- Installs the `umbra` command you'll use to manage it.

Everything lives in `/usr/local/etc/umbra` and `/usr/local/lib/umbra`. `sudo umbra uninstall`
removes it all. Running the installer again is safe: it keeps your keys and devices.
</details>

---

## 4. Open the door on your router

*(Cloud server? Skip this. Just make sure TCP and UDP 443 are open in your provider's firewall.)*

Right now your router doesn't know that connections from the internet should go to your server.
You tell it with **port forwarding**. Use the local IP the installer printed in step 3, e.g.
`192.168.1.50`.

It's three parts on every router:

- **A.** Open the router's page in a browser. The address and password are usually on a sticker on the router.
- **B.** Forward **TCP and UDP port 443** to your server.
- **C.** Reserve the server's address, so it stays the same and the rule keeps working.

Open yours below for the exact clicks and field names. The
[setup page](https://swiftakira.github.io/umbra/setup/#s4) shows the same, with your server's IP
already filled in.

<details>
<summary><b>FRITZ!Box</b> (AVM / FRITZ!)</summary>

**A · Open the router page:** `fritz.box` or `192.168.178.1`. The password is on the label underneath the FRITZ!Box, next to *FRITZ!Box password* (unless you changed it).

**B · Forward port 443 to your server**

1. Go to **Internet → Permit Access** and open the **Port Sharing** tab.
2. Click **Add Device for Sharing** and pick the server under **Device**. Not in the list? Choose *Enter the IP address manually* and type your server's IP.
3. Click **New Sharing**, choose **Port Sharing**, set **Application** to **Other application** and fill in rule 1. Make sure the sharing is switched on, then click **OK**.
4. A FRITZ!Box can't do TCP and UDP in one rule, so click **New Sharing** again and fill in rule 2, the same but with **UDP**. Then click **Apply**.

*Rule 1:*

| New Sharing · Port Sharing | |
| --- | --- |
| Application | Other application |
| Name | umbra-tcp |
| Protocol | TCP |
| Port to device | 443 |
| through port | 443 |
| Port requested externally (IPv4) | 443 |

*Rule 2:*

| New Sharing · Port Sharing | |
| --- | --- |
| Application | Other application |
| Name | umbra-udp |
| Protocol | UDP |
| Port to device | 443 |
| through port | 443 |
| Port requested externally (IPv4) | 443 |

**C · Keep the server on the same address**

1. Go to **Home Network → Network**, open the **Network Connections** tab and click **✎** (Edit) next to the server.
2. On the **Home Network** tab, tick **Assign permanent IPv4 address** (older FRITZ!OS: *Always assign this network device the same IPv4 address*), check it says your server's IP, and click **Apply**.

**Good to know**

- A yellow **!** next to *Port assigned externally* means 443 was already taken, usually by the FRITZ!Box itself. Check *Internet → Permit Access → FRITZ!Box Services → TCP port for HTTPS*: if it says 443, change it to another number, then delete and re-add the two umbra rules.
- Leave *Permit independent port sharing* off. Umbra doesn't need it.
- Port sharing needs a **public IPv4 address**. Some cable and fibre lines (called *DS-Lite*) don't have one: ask your provider for a full IPv4 address. `sudo umbra doctor` warns you about this.

Official help: [FRITZ!: port sharing](https://uk.fritz.com/service/knowledge-base/dok/FRITZ-Box-7690/893_Configuring-static-port-sharing-in-the-FRITZ-Box/) · [FRITZ!: same IP address every time](https://uk.fritz.com/service/knowledge-base/dok/FRITZ-Box-7690/201_Configuring-FRITZ-Box-to-always-assign-the-same-IP-address-to-a-network-device/)

</details>

<details>
<summary><b>TP-Link</b> (Archer and Deco)</summary>

**A · Open the router page:** `tplinkwifi.net` or `192.168.0.1`. Log in with the password you chose when you first set it up (or your TP-Link ID). Very old models: *admin* / *admin*. Have a **Deco**? Use the Deco app instead: see below.

**B · Forward port 443 to your server**

1. Go to **Advanced → NAT Forwarding → Port Forwarding** and click **Add**. On some models it's called **Virtual Servers**, in the same menu.
2. Fill it in like this, tick **Enable This Entry** and click **Save**. *ALL* covers TCP and UDP, so one rule is enough.

| Port Forwarding · Add | |
| --- | --- |
| Service Name | umbra |
| Device IP Address | your server's IP |
| External Port | 443 |
| Internal Port | 443 |
| Protocol | ALL |

**C · Keep the server on the same address**

1. Go to **Advanced → Network → DHCP Server**, find **Address Reservation** and click **Add**.
2. Enter the server's **MAC Address** (it's next to the server in the router's list of connected devices) and your server's IP as the **IP Address**. Make sure it's enabled, then save.

**Good to know**

- **Deco mesh:** in the Deco app, go to *More → Advanced → NAT Forwarding → Port Forwarding → +*, pick the server as *Internal IP* and enter 443 for both ports (if it asks for a protocol, choose all or both). To reserve its address: *More → Advanced → Address Reservation → +*.
- Leave **Remote Management** off (*Advanced → System → Administration*): when it's on, it can use port 443 itself.
- TP-Link routers hand out **192.168.0.x** addresses, so your server's IP probably starts with 192.168.0.
- Is this router plugged into a modem or box from your internet provider? Then that box blocks the way first: put it in **bridge mode** (ask your provider), or forward TCP and UDP 443 on that box too, to this router's own address.

Official help: [TP-Link: port forwarding](https://www.tp-link.com/us/support/faq/1379/) · [reserve an IP](https://www.tp-link.com/us/support/faq/1554/) · [Deco port forwarding](https://www.tp-link.com/us/support/faq/1797/)

</details>

<details>
<summary><b>ASUS</b> (RT, ROG and ZenWiFi)</summary>

**A · Open the router page:** `www.asusrouter.com` or `192.168.50.1`. Log in with the username and password you made when you first set up the router. On some models the default is printed on a sticker underneath.

**B · Forward port 443 to your server**

1. Go to **Advanced Settings → WAN** and open the **Virtual Server / Port Forwarding** tab.
2. Switch **Enable Port Forwarding** to **ON** (it's off by default), then click **Add profile**.
3. Fill it in like this and click **OK**. *BOTH* means TCP and UDP, so one rule is enough.

| Virtual Server / Port Forwarding · Add profile | |
| --- | --- |
| Service Name | umbra |
| Protocol | BOTH |
| External Port | 443 |
| Internal Port | 443 |
| Internal IP Address | your server's IP |
| Source IP | leave empty |

**C · Keep the server on the same address**

1. Go to **Advanced Settings → LAN**, open the **DHCP Server** tab and set **Enable Manual Assignment** to **Yes**.
2. In the list below it, pick the server under **Client Name (MAC Address)**, check the **IP Address** is your server's IP, click **+**, then **Apply**.

**Good to know**

- Using **AiCloud**? It also uses port 443 by default. Turn it off, or change *AiCloud Web access port* under *AiCloud 2.0 → Settings*.
- Newer ASUS routers hand out **192.168.50.x** addresses, so your server's IP probably starts with 192.168.50.
- Is this router plugged into a modem or box from your internet provider? Then that box blocks the way first: put it in **bridge mode** (ask your provider), or forward TCP and UDP 443 on that box too, to this router's own address.

Official help: [ASUS: port forwarding](https://www.asus.com/support/faq/1037906/) · [ASUS: reserve an IP](https://www.asus.com/us/support/faq/1000906/)

</details>

<details>
<summary><b>NETGEAR</b> (Nighthawk and Orbi)</summary>

**A · Open the router page:** `www.routerlogin.net` or `orbilogin.com`. Username **admin**, and the password you chose when you first set it up (older models: *password*). Do this in the browser: the Nighthawk and Orbi apps don't have it.

**B · Forward port 443 to your server**

1. Go to **ADVANCED → Advanced Setup → Port Forwarding / Port Triggering**.
2. Keep **Port Forwarding** selected and click **Add Custom Service**.
3. Fill it in like this and click **Apply**. *TCP/UDP* covers both, so one rule is enough.

| Port Forwarding · Add Custom Service | |
| --- | --- |
| Service Name | umbra |
| Service Type | TCP/UDP |
| External Starting Port | 443 |
| External Ending Port | 443 |
| Use the same port range for Internal port | ✓ ticked |
| Internal IP address | your server's IP |

**C · Keep the server on the same address**

1. Go to **ADVANCED → Setup → LAN Setup**, and under **Address Reservation** click **Add**.
2. Tick the server in the list (or type your server's IP, its MAC address and a name), then click **Apply**.
3. Restart the server so it picks up the reserved address: `sudo reboot`.

**Good to know**

- On an **Orbi** the menus are the same; log in at orbilogin.com.
- If the router is in **AP mode** (another router does the routing), forward the port on that other router instead.
- Is this router plugged into a modem or box from your internet provider? Then that box blocks the way first: put it in **bridge mode** (ask your provider), or forward TCP and UDP 443 on that box too, to this router's own address.

Official help: [NETGEAR: port forwarding](https://kb.netgear.com/24290/) · [NETGEAR: reserve an IP](https://kb.netgear.com/25722/)

</details>

<details>
<summary><b>Ziggo</b> (SmartWifi modem, Connectbox)</summary>

**A · Open the router page:** `smartwifiweb.ziggo.nl` or `192.168.178.1`. Easiest is **SmartWifi web** (the first link): log in with your *Mijn Ziggo* e-mail and password, plus a code by text message. At home you can also use 192.168.178.1 with the password on the sticker underneath (*Settings password*); click past the browser's certificate warning. Pick one of the two and stick with it: rules made in one don't show up in the other. The pages are in Dutch, so the English is in brackets.

**B · Forward port 443 to your server**

1. Click **Port Forwarding** in the menu on the left, then **Nieuwe regel aanmaken** (create a new rule).
2. Fill it in like this and click **Regel toevoegen** (add rule). The IP field only wants the **last number** of your server's address. *UDP/TCP* covers both, so it's one rule: don't add a second one, the modem refuses it as *Overlappende regel*.

| Port Forwarding · Nieuwe regel | |
| --- | --- |
| IP-adres | the last number of your server's IP |
| Lokale startpoort | 443 |
| Lokale eindpoort | 443 |
| Externe startpoort | 443 |
| Externe eindpoort | 443 |
| Protocol | UDP/TCP |
| Ingeschakeld | Aan |

**C · Keep the server on the same address**

1. Go to **Geavanceerde instellingen → DHCP** (advanced settings), scroll down to **Lijst IPv4 gereserveerd** (reserved list) and click **Apparaat toevoegen** (add device).
2. Pick the server from the list (or type just the last number, the last number of your server's IP), click **Apparaat toevoegen**, then **Wijzigingen toepassen** (apply changes).

**Good to know**

- Using the page at 192.168.178.1 instead? On a Connectbox it's *Geavanceerde instellingen → Beveiliging → Poort forwarding → Voeg nieuwe regel toe*, with the same ports and protocol *Alle* (all).
- Error *Overlappende regel* (overlapping rule)? Turn off UPnP (*Geavanceerde instellingen → UPnP*) and delete any rule it made for 443.
- No *Port Forwarding* menu? After a restart it can take about 30 minutes to appear. If it never does, check your public IP: one starting with 213.127 is an old DS-Lite connection without its own IPv4 address. Ask Ziggo to switch you to a regular one.
- Is the modem in **bridge mode** because you have your own router behind it? Then do this on your own router instead: pick its brand above.

Official help: [Ziggo Community: port forwarding](https://community.vodafoneziggo.nl/t5/Producttips-Updates/Port-forwarding-op-het-SmartWifi-modem-voorheen-Connectbox/ba-p/653799) · [Ziggo: logging in to your modem](https://www.ziggo.nl/klantenservice/internet-wifi/modem-inloggen)

</details>

<details>
<summary><b>KPN</b> (KPN Box 12 and 14, Experia Box)</summary>

**A · Open the router page:** `mijnmodem.kpn` or `192.168.2.254`. The user name *admin* is already filled in. The password is the **Admin password** on the sticker on the back (unless you changed it). The pages are in Dutch, so the English is in brackets.

**B · Forward port 443 to your server**

1. Click **Beveiliging** (security) in the menu on the left, then **Port forwarding** along the top. It opens on IPv4, which is the one you want.
2. Choose **Nieuw** (new) as the service, fill it in like this and click **Opslaan** (save). *Both* covers TCP and UDP, so one rule is enough.

| Port forwarding · Nieuw | |
| --- | --- |
| Service | Nieuw, named umbra |
| Protocol | Both |
| Internet IP adres | leave empty |
| Internet poort nummer | 443 |
| Doel IP-adres | your server's IP |
| Doel poort nummer | 443 |

**C · Keep the server on the same address**

1. Click **Thuisnetwerk** (home network) on the left, then **IP-adres reserveren** (reserve IP address) along the top.
2. Pick the server in the drop-down: its IP and MAC address fill in by themselves. Check it says your server's IP, then click **Toevoegen** (add).

**Good to know**

- KPN boxes hand out **192.168.2.x** addresses, and the box itself is **192.168.2.254**, not .1. If you gave the server a fixed address by hand, its gateway has to be 192.168.2.254 or the forwarding quietly fails. Easier: let the box reserve the address, as in C.
- Rules stopped working after the box updated itself? KPN's advice is a factory reset, then adding the rules again.

Official help: [KPN: port forwarding](https://community.kpn.com/kennisbank-modem-instellingen-171/modems-met-kpn-software-port-forward-instellen-upnp-aanzetten-593715) · [KPN: reserve an IP](https://community.kpn.com/kennisbank-modem-instellingen-171/modems-met-kpn-software-dhcp-binding-vast-ip-instellen-593711)

</details>

<details>
<summary><b>Something else</b> (Any other brand)</summary>

**A · Open the router page:** `192.168.1.1` or `192.168.0.1` or `192.168.1.254` or `10.0.0.1`. One of these usually opens it. The address and password are almost always on a sticker on the router. Still lost? Search for *"your router's model" port forwarding*.

**B · Forward port 443 to your server**

1. Look for **Port forwarding**. Often it's under *Advanced*, *Network* or *Security*, and some routers call it *Virtual server*, *NAT*, *Port mapping* or *Applications & Gaming*.
2. Add a rule like this one, then save. If the protocol can't be *Both* / *TCP/UDP*, add two rules: one for TCP and one for UDP.

| Port forwarding · new rule | |
| --- | --- |
| Name | umbra |
| Protocol | Both (TCP + UDP) |
| External port | 443 |
| Internal IP | your server's IP |
| Internal port | 443 |

**C · Keep the server on the same address**

1. Look for **DHCP reservation** (also called *Static lease*, *Address reservation* or *Fixed IP*), usually under *LAN* or *Network*.
2. Pick the server from the list of devices, or add your server's IP with the server's MAC address, and save.

Official help: [portforward.com has screenshots for most models](https://portforward.com/router.htm)

</details>

Then, on the server, run:

```bash
sudo umbra doctor
```

It checks the server side: the service, the ports, your public IP and CGNAT (below). It can't see
your router from the outside, so the real proof is the test in [step 6](#6-test-it-before-you-travel).

### CGNAT: the one thing that can stop a home server

Some internet providers share one public IP between many customers ("CGNAT"). Port forwarding
can't work then. `sudo umbra doctor` looks for it and tells you. To check by hand, compare the
**WAN / Internet IP** shown in your router with your public IP at
[whatismyip.com](https://www.whatismyip.com). If they're different, or the router's starts with
`100.64` to `100.127`, you're behind CGNAT. Options:

- Ask your provider for a **public IPv4 address**. Often free or a few euros a month, just call.
- Use a cloud VPS instead (see section 1).

### Extra, before you travel: port hopping

In blocking waves the firewall sometimes blocks a single port. **Port hopping** makes Turbo jump
to a different port every 10 to 30 seconds, across a range of 256 ports, so blocking one port
doesn't stop it. It's optional, and takes one more router rule:

1. On your router, add one more rule like the ones above, but for a **range**: protocol **UDP**,
   external ports **20000 to 20255**, internal ports **20000 to 20255** (the same), to your
   server's IP. Routers ask for a range as two boxes (start and end) or as `20000-20255`
   (ASUS: `20000:20255`). On a FRITZ!Box, enter *Port to device* **20000** through **20255** and
   *Port requested externally* **20000**; it refuses ranges wider than 256 ports. On a cloud
   server, allow UDP 20000–20255 in the provider's firewall.
2. On the server:

   ```bash
   sudo umbra hop on
   ```

3. It prints your links again, now with a fourth one, **Turbo Hop**. If the server is already in
   the app, remove it there first, then paste all the links again (step 5): the app takes Turbo
   Hop for a copy of Turbo and skips it otherwise. Plain Turbo on port 443 stays as a backup.

If your router can't forward a range, skip this: everything else works without it. If the rule is
missing, the app simply doesn't use Turbo Hop. Turn it off again with `sudo umbra hop off`.

### Extra: a relay through Cloudflare, for when your address gets blocked

If the firewall blocks your server's address, every way in that goes straight to it stops. A
**relay** goes through Cloudflare instead: the app connects to Cloudflare, Cloudflare connects to
your server. It's slower from China, but it's there when nothing else is. You need a domain on
Cloudflare (free plan is enough to try it):

1. In Cloudflare, add a DNS record: type **A**, a name such as `relay` (so
   `relay.example.com`), your server's public IP, **Proxied** (the orange cloud) on. Under
   SSL/TLS, set the mode to **Full**.
2. On your router or cloud firewall, forward/allow **TCP 2053** to the server (like step 4).
3. On the server:

   ```bash
   sudo umbra cdn on relay.example.com
   ```

4. It prints your links again with one more, **Relay**. Add it to the app (step 5).

The relay's port only answers Cloudflare's addresses, so nobody can find it by scanning your IP.
Other ports Cloudflare passes through work too (2083, 2087, 2096, 8443): `sudo umbra cdn on
relay.example.com 8443`. If your IP changes, update the DNS record (or use a dynamic DNS client
that updates Cloudflare). Turn it off with `sudo umbra cdn off`.

---

## 5. Add it to the app

1. Install Umbra on your phone or computer ([downloads](../README.md#get-the-app)).
2. Get the three links onto that device:
   - **Easiest:** in your SSH window on the laptop, select all three lines and copy them. Send them
     to yourself through something end-to-end encrypted (e.g. Signal's *Note to Self*, or AirDrop).
   - **Or scan the QR code** with your phone's camera (or any QR app) and copy the text it shows.
   - Lost the window? `sudo umbra share` shows them again.
3. Copy all three links, open Umbra and tap **Add your server** (or **Add** on the *Servers* tab).
4. Tap **Paste from clipboard**. If that doesn't work, paste into the box and tap **Add server**.

The app says **"3 servers added. Automatic mode will use the fastest one."** You'll see them as
*Home · Stealth*, *Home · Stealth+* and *Home · Turbo*. Leave **Automatic** selected: it uses the
fastest one that works and switches by itself if one gets blocked.

**Anyone with the links can use your server**, so treat them like a password: don't post them
anywhere public. Each device should get its own link (see [section 8](#8-add-family-and-friends))
so you can revoke one without touching the others.

---

## 6. Test it before you travel

Do this at home, but **not on your home Wi-Fi** (many routers can't loop back to themselves):

1. Turn off Wi-Fi on your phone, so you're on mobile data.
2. Open Umbra and tap the big button. It should say **Protected** within a few seconds.
3. Wait about 15 seconds. It should **stay** on *Protected*, with a latency number under the
   server name. If it switches to **Server not answering**, your phone can't reach the server:
   check port forwarding and CGNAT (step 4).
4. The **Websites see you in** card should show your home city.
5. Open a browser and visit any website.

If it doesn't connect, run `sudo umbra doctor` on the server and see [Troubleshooting](#10-troubleshooting).

> Install the app and import your links **before** you go to China: app stores and GitHub can be
> hard to reach from there.

---

## 7. If your home IP address changes (dynamic IP)

Most home connections get a new public IP now and then (often after a router restart). Your links
contain the IP, so they'd stop working. `sudo umbra doctor` tells you when this happened.

**Quick fix:** run this on the server:

```bash
sudo umbra address auto
```

It prints new links. In the app, remove the old ones (*Servers* → tap a server → **Remove server**)
and paste the new ones.

**Permanent fix:** give your server a **name** that always points to your current IP (dynamic DNS):

- **Your router** may have it built in: look for *DDNS* in the router settings. The easiest option.
- **Your own domain** (most reliable from China): buy a cheap domain, put its DNS at a provider
  with an API (e.g. Cloudflare, *DNS only*, grey cloud), and run a small DDNS updater on the server
  (e.g. [`ddclient`](https://ddclient.net)).
- **Free DDNS** like [DuckDNS](https://www.duckdns.org) also works and is easier, but some free DDNS
  domains are unreliable inside China. Keep the IP-based link as a backup.

Then point your links at the name, e.g. `sudo umbra address home.yourdomain.com`, and re-import
them once. From then on, IP changes no longer matter.

---

## 8. Add family and friends

```bash
sudo umbra add moms-phone     # prints links + QR for a new device
sudo umbra list               # see all devices
sudo umbra share moms-phone   # show a device's links again
sudo umbra remove moms-phone  # instantly revoke that device
```

Remember: everyone you add uses **your home upload speed**.

---

## 9. Keep it healthy

```bash
sudo umbra update    # newest pinned Xray + this tool (do this every month or two)
sudo umbra status    # is it running?
sudo umbra logs      # live log, Ctrl+C to quit
sudo umbra doctor    # check everything, with the fix for anything it finds
```

If `umbra doctor` says your **cover website** is one Xray warns about (servers set up before
0.1.7 could get a Microsoft one), run `sudo umbra cover`: it picks another and shows your new
links. On every device, remove the server in the app first, then paste the new links (the app
skips links it takes for copies of ones it has); `sudo umbra share <device>` shows the others'.

Also keep Ubuntu itself updated: `sudo apt update && sudo apt upgrade`. Ubuntu installs security
updates automatically by default; on Debian or Raspberry Pi OS, turn that on with
`sudo apt install unattended-upgrades`.

The server restarts Umbra automatically after a reboot or power cut.

---

## 10. Troubleshooting

| What you see | What to do |
| --- | --- |
| App says *Server not answering* | The app is connected but nothing reaches your server. On mobile data: check port forwarding and CGNAT (step 4), and that the server is on. On your home Wi-Fi: that's normal, see below. |
| App says *Couldn't connect* | `sudo umbra doctor` on the server. Most often: port forwarding (step 4) or the public IP changed (step 7). |
| Works on home Wi-Fi but not on mobile data | Port forwarding isn't set up, or you're behind CGNAT (step 4). |
| Works on mobile data but not on home Wi-Fi | Normal: many routers can't loop back. It will work everywhere else. |
| Doesn't work on a hotel, school or office Wi-Fi | Some networks block it or keep devices apart. Try mobile data to be sure your server is fine. |
| Stealth stopped working in China, Turbo still works | Normal during blocking waves. Automatic mode already switched for you. |
| Nothing works in China at all | Your IP may be blocked. Ask your provider for a new IP (or restart the router if your IP is dynamic), then `sudo umbra address auto` and re-import. A second server is the best insurance. |
| Slow in China | Evenings in China are congested on every route; try the *Turbo* server in the app. On cable/DSL, check your home **upload** speed (section 1). |
| `Port 443 is already used by another program` | Something else (usually a web server like nginx or apache) uses 443. Stop it, or install on another port (a bit easier to spot): `curl -fsSL https://swiftakira.github.io/umbra/install.sh \| sudo UMBRA_PORT=8443 bash`. Then forward 8443 instead of 443 in step 4. |
| `This installer supports Ubuntu, Debian and Raspberry Pi OS` | Your server runs another Linux. Reinstall it with Ubuntu (step 2). |
| `sudo: umbra: command not found` | Run the install command again; it's safe to repeat. |

Still stuck? [Open an issue](https://github.com/SwiftAkira/umbra-releases/issues) with the output of
`sudo umbra doctor` (it never prints your keys).

---

## 11. Staying under the radar

- **Set everything up before you leave.** Logging into your server over SSH from inside China
  draws attention to its IP, and Umbra deliberately can't reach your home network. If something
  needs fixing, ask someone at home; the usual fixes are one command each.
- **Don't share your links publicly.** One server, a few trusted people.
- **Expect waves.** Blocking gets stricter around sensitive dates (early March, early June,
  October) and big summits held in China. A second server is the best insurance.
- **Keep the defaults.** Port 443, a big cover website and a Chrome fingerprint are the least
  suspicious combination. The [anti-censorship notes](anti-censorship.md) explain why.

---

<sub>Using circumvention tools may be restricted where you are. You're responsible for how you use
this software. See the [license](../LICENSE.md).</sub>
