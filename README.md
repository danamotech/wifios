<div align="center">

# WIFI.OS

**ISP billing & network management for Kenyan ISPs and WISPs**

Hotspot, PPPoE and static-IP billing on M-Pesa · MikroTik provisioning · field operations

[![Version](https://img.shields.io/github/v/release/ManLikeGanga19-tech/wifios?label=version)](https://github.com/ManLikeGanga19-tech/wifios/releases)
[![Status](https://img.shields.io/badge/status-in%20production-0a7)](https://wifios.co.ke)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[**Website**](https://wifios.co.ke) · [**Live demo**](https://demo.wifios.co.ke) · [**Documentation**](https://docs.wifios.co.ke) · [**Pricing**](https://wifios.co.ke/pricing) · [**Changelog**](CHANGELOG.md)

<img src="media/console-dashboard.png" alt="WIFI.OS ISP console — business overview dashboard" width="100%">

</div>

## What is WIFI.OS?

WIFI.OS is a multi-tenant SaaS platform that runs the business side of an internet service
provider: collecting payments, switching customers on and off at the router, and managing the
network and the field team. Each ISP gets its own console at `<name>.wifios.co.ke`, with its
own captive portal, staff accounts and fully isolated data.

It has been in production since July 2026.

> This repository is the public home of WIFI.OS: releases, changelog and product overview.
> The source code is private.

## Features

### 💳 Billing & payments
- **M-Pesa built in.** STK Push and C2B paybill with per-client account numbers; payments
  reconcile automatically.
- **Every connection type.** Hotspot plans and vouchers, PPPoE subscribers, and static-IP
  clients, all on one billing engine.
- **Anniversary billing with auto-suspend and restore.** Suspended clients are redirected to
  a payment page and restored the moment they pay.
- **A wallet with full ledger.** Every shilling attributed, withdraw to M-Pesa or bank.
- Off-system payments (cash, bank), loyalty points, CSV import from other billing systems.

<img src="media/pppoe-clients.png" alt="PPPoE broadband clients list" width="100%">

### 📡 Network & provisioning
- MikroTik RouterOS v7 provisioning over an encrypted WireGuard management plane.
- Plan changes, suspensions and credential resets pushed straight to the router.
- Near-real-time online/offline status for every client.
- Slow-speed diagnostics, automatic TCP-MSS clamp repair, router load trending.

<img src="media/network-capacity.png" alt="Network capacity — towers and sectors with utilisation" width="100%">

### 🗺️ Field operations
- Live network map: towers, clients, routers and leads, with a demand heatmap.
- Fibre outside-plant mapping with capacity and outage blast-radius.
- Technician fleet tracking, nearest-technician dispatch, one-tap navigation, tickets.

### 📊 Insight
- Revenue, collections, MRR, renewals, churn and retention, live.
- Reports by plan, payment source and time of day.

<img src="media/reports.png" alt="Reports" width="100%">

### 🔒 Security & access
- Role-based access with owner-editable roles; organisation-wide two-factor authentication.
- Money actions confirmed with TOTP; sessions in httpOnly cookies, never browser storage.
- Independent security audit completed; strict CSP and HSTS across every surface.

## Screenshots

| Wallet & ledger | Two-minute signup |
|---|---|
| <img src="media/wallet-ledger.png" alt="Wallet and ledger"> | <img src="media/signup.png" alt="ISP signup"> |

Explore everything hands-on in the read-only demo: **[demo.wifios.co.ke](https://demo.wifios.co.ke)**.

## Built with

| | |
|---|---|
| **Backend** | Python 3.12 · Django 5 · Django REST Framework · PostgreSQL 16 · Celery · Redis |
| **Frontends** | React 19 · Vite · Tailwind CSS v4 · Astro |
| **Payments** | Safaricom Daraja (M-Pesa STK Push & C2B) |
| **Network** | MikroTik RouterOS v7 · WireGuard |
| **Platform** | Docker · Caddy (automatic TLS) · GitHub Actions CI/CD with security scanning |

## Releases

Versions follow [Semantic Versioning](https://semver.org). See [Releases](https://github.com/ManLikeGanga19-tech/wifios/releases)
and the [changelog](CHANGELOG.md).

## Get started

Run an ISP? [Sign up at wifios.co.ke](https://wifios.co.ke), with a one-month free trial.
Questions: **[hello@wifios.co.ke](mailto:hello@wifios.co.ke)**

---

<sub>© 2026 Danamo Tech Ltd. WIFI.OS is a Danamo Tech Ltd product, built in Nairobi, Kenya. Proprietary software. All rights reserved. See [LICENSE](LICENSE).</sub>
