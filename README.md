<p align="center">
  <img src="assets/cover.svg" alt="KOPS - Kromiqa Operations Console" width="100%">
</p>

# KOPS: Kromiqa Operations Console

KOPS is the admin app I built to run [Kromiqa](https://github.com/AhmedAljbry/Kromiqa), my AI photo editor, in production. It is a separate Flutter app that talks to Kromiqa's admin API. From it I can see the health of the GPU workers, manage users and credits, follow revenue, and react to alerts from my phone.

## What it does

<p align="center">
  <img src="assets/modules.svg" alt="KOPS modules" width="100%">
</p>

- **Overview & health:** service status, running and queued jobs, GPU utilization, observed workers, queue limit.
- **Users & devices:** search by device or user ID, device details and issues, block or unblock a device.
- **Credits & entitlement:** credit ledger, reserved vs. consumed credits, manual adjustments, renewing free credits, subscriptions about to expire.
- **Revenue intelligence:** revenue per active user and per cloud operation, cloud processing cost, revenue by ad format and country.
- **Monetization & ads:** a global ads switch and production-ads activation, with ad request, load, impression and failure counts.
- **Reports:** usage report, most used tools, tool analytics by date range, CSV export.
- **Operational alerts:** alert policy and thresholds, with push alerts sent to the admin's phone.
- **Configuration:** versioned configuration with rollback, plus a read-only mode.
- **Security:** multi-factor sign-in, admin sessions that can be signed out and revoked, and an administrative timeline.

## Tech

Flutter · Dart · Firebase (Auth with MFA, Cloud Messaging) · Kromiqa admin API (Cloudflare Worker).

## Why there is no code or APK here

KOPS controls a live service: users, credits and revenue. For security, neither the source code nor the app is public. This page explains what it does. I'm happy to give a live demo in an interview.

---

Built by **Ahmed Algabri** · [LinkedIn](https://www.linkedin.com/in/ahmed-algabri) · [GitHub](https://github.com/AhmedAljbry)
