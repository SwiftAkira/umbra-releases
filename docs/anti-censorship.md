# How Umbra gets through the Great Firewall

Notes on what works in mainland China (as of November 2026), what Umbra uses, and what to fall
back to. Sources are linked next to each claim. Peer-reviewed measurements and Xray maintainer
statements are the most trustworthy; anecdotes are marked as such.

## TL;DR: the fallback ladder

The server installer sets up rungs 1, 2 and 4 on a single port (443), and rung 3 with
`sudo umbra cdn on` (Umbra Cloud servers have it, with a CDN name from the account API). The app imports them
as one group and **automatically** uses the fastest one that works (Xray's `leastPing`
balancer + observatory), so if one gets blocked, traffic just moves to the next.

| # | Method | Why | In Umbra |
| --- | --- | --- | --- |
| 1 | **VLESS + REALITY + XTLS Vision** (TCP 443) | Borrows a real website's TLS handshake; Vision removes the "TLS inside TLS" fingerprint. Still the most resilient common setup. | ✅ "Stealth" |
| 2 | **VLESS + XHTTP + REALITY** (same port) | Traffic really *is* HTTP/2, which is where the GFW's checks are heading. Different traffic shape from rung 1. | ✅ "Stealth+" |
| 3 | **VLESS + XHTTP + TLS via a CDN** (e.g. Cloudflare) | Survives your server's IP being blocked, because China won't block whole CDN ranges. Slow from China. | ✅ "Relay" (`umbra cdn on`, needs a domain on Cloudflare) |
| 4 | **Hysteria2 + Salamander** (UDP 443) | Completely different layer (QUIC/UDP). Salamander makes packets look random, so there's no SNI to read. Would have survived the 2025 TCP/443 reset incident. | ✅ "Turbo" |
| 5 | **Rungs 1–2 on a second server** (different network) | Structural diversity beats any single trick. | ✅ add more servers |

All of these run inside **Xray-core**, so the app needs only one engine.

## What gets servers blocked

The main risk is **IP blocking, not protocol detection**.

- **March 2026 wave ("Two Sessions").** Lots of REALITY servers were blocked, but Xray's lead
  developer says REALITY itself wasn't the main cause. Many REALITY servers survived, and AnyTLS
  and NaiveProxy servers were hit even harder. Blocks clustered on IP ranges of popular proxy
  hosting providers, on implausible cover sites (e.g. `itunes.apple.com` on a cheap VPS) and on
  non-443 ports. [M] [t.me/projectXtls/1631](https://t.me/projectXtls/1631)
- **His risk heuristic**, admittedly speculative [M]
  ([t.me/projectXtls/1633](https://t.me/projectXtls/1633)):
  popular VPS host (+50), panel over plain HTTP (+50), server not blocking traffic back to China
  (+40), SSH logins from inside China (+30), obscure SNI / SNI not matching the server's network /
  non-443 port (+20), non-Chrome TLS fingerprint (+10). The GFW is moving toward checking whether
  traffic after the handshake looks like real HTTP/2.
- **Xray now warns about it.** Since v26.3.27, Xray prints warnings for Apple/iCloud cover
  sites and non-443 ports, and probes the cover site's TLS behavior at startup to close a
  detection gap. [M] [release notes](https://github.com/XTLS/Xray-core/releases/tag/v26.3.27)
- **User reports.** Hundreds of REALITY IPs blocked in March 2026 with "non-native" SNIs [A]
  ([#5758](https://github.com/XTLS/Xray-core/discussions/5758)). A Japanese VPS on a non-443 port
  blocked within 2 days in Oct 2026 [A] ([#7285](https://github.com/XTLS/Xray-core/issues/7285)).

**How Umbra responds:** port 443 always, a mainstream cover site that isn't Apple or behind a CDN
(chosen at random from a vetted list, so not every Umbra server looks alike), Chrome fingerprint,
the server blocks traffic to Chinese IPs, and the guide recommends a **home connection**
over popular VPS providers and warns against SSH from inside China.

## Known detection techniques

- **Fully encrypted traffic heuristic** (USENIX Security 2023). Looks at the first packet of a
  TCP connection. Traffic that starts like TLS or HTTP is exempt, so REALITY and XHTTP aren't
  affected; plain Shadowsocks is. It only targeted popular VPS ranges and left UDP alone. [P]
  [gfw.report](https://gfw.report/publications/usenixsecurity23/en/)
- **TLS-in-TLS detection.** Tunnelling a TLS handshake inside another TLS connection is detectable
  even with padding [P] ([USENIX Sec '24](https://www.usenix.org/conference/usenixsecurity24/presentation/xue)).
  Cross-layer round-trip times can fingerprint proxies in general [P]
  ([NDSS](https://www.ndss-symposium.org/ndss-paper/the-discriminative-power-of-cross-layer-rtts-in-fingerprinting-proxy-traffic)).
  XTLS Vision exists specifically to defeat the first; plain Trojan doesn't have it.
- **SNI-based QUIC blocking** (USENIX Security 2025). Since April 2024 the GFW decrypts QUIC
  Initial packets and blocks by SNI. [P] [gfw.report](https://gfw.report/publications/usenixsecurity25/en/)
  Hysteria2 with **Salamander** scrambles every packet, so there's no SNI to read.
- **20 August 2025: unconditional TCP/443 resets.** For about 74 minutes, every TCP connection on
  port 443 was reset regardless of content, whether REALITY, CDN or plain HTTPS. Other ports and UDP
  were fine. [P] [gfw.report](https://gfw.report/blog/gfw_unconditional_rst_20250820/en/)
  This is why Umbra always ships a **UDP** fallback.
- **UDP throttling.** Some Chinese ISPs throttle or block long-lived UDP flows, often per port. [M]
  [Hysteria docs](https://v2.hysteria.network/docs/advanced/Port-Hopping/). Port hopping helps.
  No systematic 2025–2026 measurements exist; mostly anecdotes.

## Other protocols, briefly

| Protocol | Status in China | In Xray? |
| --- | --- | --- |
| Trojan | TLS-in-TLS without Vision; mass-blocked in Oct 2022 [P] ([gfw.report](https://gfw.report/blog/blocking_of_tls_based_circumvention_tools/en/)) | yes (deprecated) |
| Shadowsocks-2022 | Random-looking first packet → target of the fully-encrypted heuristic | yes |
| VMess | Old and fingerprintable | yes (deprecated) |
| ShadowTLS v3 | Considered flawed by the community [A] | no |
| AnyTLS | Blocked "even harder" in March 2026 [M/A] | no |
| TUIC v5 | QUIC, same SNI/UDP exposure as Hysteria2 but no Salamander | no |
| NaiveProxy | Also hit in March 2026 [A] | no |
| WireGuard | Fixed handshake sizes, easily blocked [A] | yes (needs extra obfuscation) |
| VLESS Encryption (ML-KEM) | Not meant for direct bypass; useful **inside** a CDN path to hide the UUID [M] ([#5067](https://github.com/XTLS/Xray-core/pull/5067)) | yes |

The Umbra app can still import Trojan, VMess and Shadowsocks links (useful for existing
subscriptions), but the server only sets up the three methods above.

## 2026: what's new

**The firewall's own code leaked.** In September 2025, source code and documents from Geedge (a
company that builds this kind of firewall, including for China) leaked and have since been
analysed ([USENIX Security '26](https://www.usenix.org/system/files/usenixsecurity26-ablove.pdf),
[InterSecLab](https://interseclab.org/wp-content/uploads/2025/09/The-Internet-Coup_September2025.pdf)) [L]:

- Rules can match TLS fingerprints (JA3/JA4), the first packets in each direction, the SNI, the
  **ASN** (which network an IP belongs to) and the country.
- Besides blocking, it can **slow a connection down** or **block it only after a number of packets**.
- It can flag **large, unidentified flows and block them after a set time** (e.g. 24 hours), and keeps
  a **reputation per subscriber**. Someone known to use a VPN gets their next unknown heavy flows treated
  as suspicious, which can expose a new server they switch to. (That's the export product; how much of
  it runs in China isn't measured.)

**Measured since our first notes:**

- **TLS-in-TLS** (the pattern of a TLS handshake inside another one) can be spotted with 0.05–0.2%
  false positives. Detection rates: VLESS over TLS 75%, **XTLS Vision 51%**, NaiveProxy 33%, and
  **12–37% when connections are multiplexed**. Padding alone doesn't help, and a censor only needs to
  catch one flow to block the IP ([USENIX '24](https://www.usenix.org/system/files/usenixsecurity24-xue-fingerprinting.pdf)) [P].
- **QUIC:** the firewall only reads the **first packet** of a UDP flow. After it blocks one, it blocks
  that **IP and port** for 180 s, so a different destination port gets through
  ([USENIX '25](https://gfw.report/publications/usenixsecurity25/en/)) [P]. Hysteria2 with Salamander
  looks random from the first packet, so it's outside that check.
- **Provinces add their own blocking.** Henan blocks ~4.2 million domains by SNI, five times the national
  list ([S&P '25](https://gfw.report/publications/sp25/en/)) [P]; similar reports from Fujian in 2026 [A].
  A cover site that works nationally can still be blocked there.

**Not proven, but watched:** active probing that tells REALITY apart from the real cover site (three
proofs of concept, none seen in the wild; the first was fixed in Xray 25.6.7) [M/A]; machine-learning
classifiers (the leaked papers claim them, no measurement shows them blocking REALITY or XHTTP) [L];
and a blocking wave from about **26 October 2026**, reported mostly **by port**, with Hysteria2
reportedly hit least [A].

**How Umbra's methods hold up:**

| Method | Status, November 2026 |
| --- | --- |
| Stealth (REALITY + Vision) | Works. Its biggest remaining fingerprint is the maximum record size; a CloseNotify fingerprint was fixed in September 2026 [M]. When a server does get caught, it looks like the IP going silent, not a reset [A]. |
| Stealth+ (XHTTP) | Works, no published detection. Multiplexing is the best measured counter to TLS-in-TLS, so it's probably the hardest of the TCP methods to spot [P/I]. Splitting upload and download over different paths has no known counter yet [M]. |
| Turbo (Hysteria2 + Salamander) | Works. The firewall's QUIC checks don't see it [P]. Packet sizes still cluster around 1,200 bytes; Salamander's newer *gecko* mode randomises them [M]. |
| A home IP | Helps: the randomness check only targeted data-center ranges, and the March 2026 blocks clustered on hosting providers [P/M]. But any single IP can still be blocked. |

## Why we don't write our own protocol

We looked at it. A new protocol would have to look like a mainstream browser's TLS from the first
byte, hide the TLS-in-TLS pattern, survive replay and probing as well as REALITY does after three
years of fixes, and have no crypto mistakes. Then:

- China already blocks traffic it **can't identify**, and accepts the collateral damage [P]. A new
  protocol is unidentified by definition.
- We can't test from inside China, while REALITY and Hysteria2 are tested daily by millions of users.
- The leaks show censors prioritise popular tools [L]. A home server with a few users already gets
  that protection with Xray.

So Umbra puts its own ideas into **how the proven protocols are used**, not into new cryptography:

| | Improvement | Impact | Effort |
| --- | --- | --- | --- |
| 1 | More than one way in: friends' home servers on other providers, a name that follows IP changes, and an app that notices a silenced IP (no reply at all, rather than a reset) and moves on | High | Medium |
| 2 | A CDN path for XHTTP, with **upload and download split** (one through the CDN, one direct) | High | Medium |
| 3 | Turbo: Salamander *gecko* mode and a **port range** (port hopping), against per-port blocks and throttling | Medium–high | Low |
| 4 | Stealth+: multiplexing with randomised connection lifetimes, so there's no single long, heavy flow | Medium | Low |
| 5 | Cover sites that are plausible for a European home IP and aren't blocked in any province | Medium | Low |
| 6 | A seasonal playbook: spare ports and IPs ready before March, June and October | Medium | Medium |

Not worth it for China: a custom protocol, plain Shadowsocks-style random TCP, WireGuard, Snowflake.

**Done so far:** the port range from 3 (`sudo umbra hop on` adds a **Turbo Hop** link; Salamander's gecko
mode is still to do) and 4 (the app multiplexes Stealth+ and retires each connection after a random
5–45 minutes).

## Choosing a REALITY cover site

From the [REALITY docs](https://github.com/XTLS/REALITY) [M]:

- A real, foreign website with **TLS 1.3 and HTTP/2**, no redirect.
- Ideally on the same network as your server (hard for home servers; a mainstream site is the next best thing).
- **Never** a site behind Cloudflare/Fastly: your server would effectively proxy Cloudflare.
- Avoid Apple/iCloud (flagged by Xray since v26.3.27).
- Keep the Chrome fingerprint; Go's default TLS fingerprint is not allowed.

The installer tests a shortlist (`xray tls ping` + an HTTP/2 check) and picks one at random.

---

**Legend:** [P] peer-reviewed / GFW Report measurement · [L] analysis of the leaked Geedge firewall code
(September 2025) · [M] Xray maintainer, official docs or release notes · [A] anecdotal user report · [I] our inference. Research compiled November 2026; this changes fast.
Check [net4people/bbs](https://github.com/net4people/bbs) and [gfw.report](https://gfw.report)
for the latest.
