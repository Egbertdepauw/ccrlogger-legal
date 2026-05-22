---
permalink: /delete-account/
---

# Anchorline — Delete your account and data

_Last updated: 22 May 2026_

Anchorline is a dive logging app published by **Egbert De Pauw** (De
Spaankamer, Roosendaal, The Netherlands). This page explains how to
request deletion of your Anchorline account and the data tied to it.

## Who this applies to

Only users who have **signed in** to Anchorline have an account. If you
have only ever used Anchorline offline (no sign-in), there is no
account to delete — your dive logs live exclusively on your own device
and you can remove them with the steps under "Local-only data" below.

## How to request deletion

1. Send an email to **egbert.de.pauw@gmail.com** from the address you
   signed in to Anchorline with.
2. Subject line: **"Anchorline — delete my account"**.
3. We will confirm the request from the same email address within
   **5 working days** and complete deletion within **30 days** of
   confirmation.

If you no longer have access to the email you signed up with, mention
that in your message and we will work out an alternative identity
check.

## What gets deleted

When your account is deleted we permanently remove:

- The account record itself (email address, randomly-generated user
  ID, password hash).
- All dive logs synced from your devices (imported dive computer
  data, per-sample profiles, per-cell oxygen sensor data, deco
  schedules, all annotations).
- All equipment records (dive computers, cylinders, scrubbers, oxygen
  cells, scrubber-session history).
- All attachments (photos, PDFs, other files you uploaded against a
  dive).
- All usage events associated with your account in our analytics
  database.

Deletion is propagated within 30 days to:

- Our primary database (Supabase, EU region).
- Our file storage (Cloudflare R2).
- Backup snapshots — retained for **up to 35 additional days** under
  Supabase's standard point-in-time-recovery window, after which the
  backups are themselves overwritten.

## What may be retained

Two narrow categories may persist longer:

- **Crash reports** sent to Sentry while your account was active.
  These contain a stack trace, device model, OS version, and a random
  per-install identifier — **no email, no dive content, no file
  content**. Sentry's free tier retains them for **30 days** before
  automatic deletion.
- **Aggregated, irreversibly de-identified counts** (e.g. "across all
  beta testers, N dives were imported this week"). These have no
  link back to you and are not deleted because they no longer
  identify you.

## Local data still on your device

Deleting your account on our end **does not** wipe Anchorline's local
database on your device. To do that yourself:

- **iOS / iPadOS**: Settings → General → iPhone Storage → Anchorline →
  Delete App.
- **macOS**: drag Anchorline.app to the Trash, then `rm -rf
  ~/Library/Containers/nl.despaankamer.ccrlogger/`.
- **Android**: long-press the Anchorline icon → App info →
  Storage & cache → Clear storage → Uninstall.

Alternatively, from inside Anchorline: **Settings → Reset everything**
wipes the local database in one step. This option works whether or
not you are signed in.

## Questions

For anything not covered here, email **egbert.de.pauw@gmail.com**.
