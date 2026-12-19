# Security policy

Umbra protects people's traffic in hostile networks, so security reports are taken seriously.

## Reporting a vulnerability

**Please don't open a public issue.** Report privately through
[GitHub's private vulnerability reporting](https://github.com/SwiftAkira/umbra-releases/security/advisories/new)
("Report a vulnerability" on the Security tab).

Include what's affected (app, server installer, account API, website, config builder), how to
reproduce it, and the impact you expect. You'll get a reply as soon as possible, and credit in the fix if you'd like.

## In scope

- Leaks: traffic, DNS or the real IP escaping the tunnel when it shouldn't
- Anything that makes an Umbra server or client easier to fingerprint than intended
- The server installer: privilege, permission or key-handling problems
- The account API (Umbra Cloud): reaching another account, its devices or its servers; learning
  servers outside your own group; getting access or free days without paying; forged payment
  notifications; anything that gets past the admin or server tokens
- Builds and updates: a way to get the apps to install something the project didn't sign, and
  anything in the build workflows that could leak the signing keys
- Secrets ending up somewhere they shouldn't (logs, disk, crash reports)

Weaknesses in Xray-core itself should go to [XTLS/Xray-core](https://github.com/XTLS/Xray-core) as well.
