# Winmate Privacy Policy

Last updated: 2026-11-19
Applies to: Winmate 0.3.0 (Microsoft Store package identity `PonyRun.Winmate`)

## 1. Overview

Winmate (the "app") is an on-device system inspection and tuning utility developed and published by Pony Run. The app **does not connect to the internet, has no account system, and collects no personal data**.

## 2. What we do not collect

The app:

- makes no network requests of any kind;
- contains no telemetry, analytics, crash reporting, or advertising SDK;
- requests no personal information unrelated to its function (contacts, messages, call logs, photos, precise location, microphone, camera, etc.);
- never reads or uploads the contents of your documents, pictures, or chat history;
- never sells, shares, or discloses data to third parties.

## 3. Data read and written locally

To perform inspection and tuning, the app reads the following system information, **all processed on your device only**:

| Category | Purpose | Leaves device |
|---|---|---|
| CPU, memory, disk, battery, motherboard model | Hardware page | No |
| Installed services and startup items, with state | Services / Startup pages, allowlisted changes | No |
| OS build, uptime, power plan, visual effect settings | Overview and recommendation engine | No |
| Disk usage and cleanable junk list | Cleaner page | No |

The app stores the following files under `%LOCALAPPDATA%\Winmate-rs`, all removed on uninstall:

- `settings.json` — your preferences (language, thresholds, alerts, autostart);
- snapshot files — automatic restore points created before every system change;
- run logs (`.jsonl`) — a local audit trail of changes for rollback and self-check.

None of these files are ever transmitted. You can inspect or delete them at any time via "Open data folder" in the app.

## 4. Boundaries of system changes

The app may only modify a **fixed allowlist**: 15 service startup types, 10 startup entries, 4 visual effect settings, 3 power schemes, hibernation, and Storage Sense.

Security-related items such as Defender, Windows Update, Firewall, and BitLocker are never touched. A snapshot is taken before each change, the result is read back for verification, and any failure triggers an automatic rollback.

## 5. Permissions

- Read-only inspection works with standard user rights;
- Changing service startup types or power schemes requires administrator rights; the app prompts and asks for your confirmation before acting;
- The app never escalates silently and never performs write operations in the background without your confirmation.

## 6. Children's privacy

The app is not directed to children and collects no age or identity information.

## 7. Changes to this policy

Any change will be noted in the release notes of the new version, and the current policy is always reachable from the app's About screen.

## 8. Contact

Questions about this policy: Pony_Run@126.com
