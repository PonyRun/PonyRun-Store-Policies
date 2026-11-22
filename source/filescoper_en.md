---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 8b7693a517022b0fb68283102a31fdcf_d22e0da8e52511f19db6525400638852
    ReservedCode1: 9sVgYcnSJtU5PzPixSPEkrkR6dxzuNDgclndwOnKUvLCQ242dV6juMCQXY8AwPwH4W3sR8c7CelluxtPdDfl6mJBpZ1YGV1s1ie0eyN5nI4XplnPa1bMr0aYxbFzISet02N5HhyPNCD40olAGNIc3BF8OQpt6ydOzllruqsqfRnuJu5mfKfeSVEyWS0=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 8b7693a517022b0fb68283102a31fdcf_d22e0da8e52511f19db6525400638852
    ReservedCode2: 9sVgYcnSJtU5PzPixSPEkrkR6dxzuNDgclndwOnKUvLCQ242dV6juMCQXY8AwPwH4W3sR8c7CelluxtPdDfl6mJBpZ1YGV1s1ie0eyN5nI4XplnPa1bMr0aYxbFzISet02N5HhyPNCD40olAGNIc3BF8OQpt6ydOzllruqsqfRnuJu5mfKfeSVEyWS0=
---

# FileScoper Privacy Policy

**Effective date: 2026-11-21**
**Applies to: FileScoper 1.0**
**Publisher: Pony Run**
**Contact: Pony Run <Pony_Run@126.com>**

---

## 1. Overview

FileScoper (the "App") is a local file-search and quick-launch utility for Windows. It lets you locate files and programs with the keyboard by reading the file system index of your local NTFS volumes.

**In one sentence: the App does not connect to the internet, does not upload anything, contains no telemetry or analytics SDK, and requires no account. All indexes, settings and logs stay on your own computer.**

This policy explains what data the App processes on your device, why, where it is stored, how long it is kept, and how you can control and delete it.

## 2. What we do not do

The App **does not**:

- connect to the internet, and does not send, upload or sync any data to Pony Run or any third-party server;
- collect accounts, names, email addresses, phone numbers, contacts, location, biometric data, advertising identifiers or device fingerprints;
- embed telemetry, event tracking, crash reporting, usage statistics or automatic update checks;
- read, parse or upload the **contents** of your files (document text, image pixels, mail, chat logs, etc.);
- sell, rent or share any data for marketing purposes;
- show ads or build user profiles.

## 3. Data the App processes on your device

### 3.1 File system metadata (required for the core feature)

To build a searchable index, the App reads **file and folder metadata** on local NTFS volumes, including: file/folder names, full paths, sizes, creation/modification times, file attributes, parent-directory references, volume labels and volume serial numbers.

- Preferred path: with administrator rights, read NTFS Master File Table (MFT) records through the Windows volume device (`FSCTL_ENUM_USN_DATA`), covering the whole volume;
- Fallback path: without administrator rights, perform ordinary directory traversal to obtain directory entry names and attributes, skipping reparse points and common system-noise directories;
- **File contents are never read.** The App does not open your documents, images or databases to read the data inside them.

File and folder names may themselves contain personal information (for example, a file named after a person). Such information exists **only in local memory and in the local index snapshot** and never leaves your device.

### 3.2 Search keywords

The strings you type into the search box are used only in local memory to match against the index, and may be written to the local diagnostics log (see 3.4). They are **never uploaded**.

### 3.3 Settings

The App stores functional settings: UI language, theme (dark/light), window opacity, index-cache on/off and cache lifetime, traversal fallback cap, skip-system-directories, double-click behavior, global hotkey and its on/off switch, whether to index removable volumes, and whether to start with Windows.

### 3.4 Diagnostics log

The App writes runtime diagnostics (app version tag, volume identifiers, index source and entry count, elapsed time, cache write results, search keywords, paths of opened files and related error messages, autostart sync results) to a local log file so that you can troubleshoot on your own. The log contains **no file contents** and is **never uploaded automatically**.

## 4. Where data is stored

| Data | Location | Purpose |
| --- | --- | --- |
| Settings | `%APPDATA%\FileScoperRS\settings.json` | Stores the settings listed in section 3.3 |
| Index snapshot cache | `%LOCALAPPDATA%\FileScoperRS\cache\index_<volume>.snap` | Speeds up the next launch and avoids repeated full-volume enumeration |
| Diagnostics log | `%TEMP%\FileScoperRS_diagnostics.log` | Local troubleshooting |
| Autostart entry (optional, on by default) | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value name `FileScoper` | Starts the App after you sign in |

Portable mode: if the environment variables `FILESCOPER_SETTINGS_DIR` / `FILESCOPER_CACHE_DIR` are set, settings and cache are relocated to your chosen folders (for example next to the executable) for installation-free use.

The App creates no hidden storage outside these paths and writes nothing to any cloud location.

## 5. Permissions

- **Administrator rights (optional)**: only when running elevated can the App read the NTFS Master File Table directly for the most complete whole-volume index. If you decline elevation, the App automatically falls back to ordinary directory traversal — still functional, but coverage is limited by the traversal fallback cap. The App never elevates itself without your consent.
- **Registry write**: only when the "start with Windows" switch is on, the App writes a single Run value under the current user (HKCU); no administrator rights are needed and turning the switch off deletes that value.
- **Global hotkey, clipboard text, window messages**: used to bring up the window and to reveal a file in Explorer, all handled locally.

## 6. Network transmission and third-party sharing

- The App's build depends only on a UI toolkit (Slint) and Windows system APIs. It **contains no networking library**, so there is no outbound data channel.
- The App **does not share, transfer or sell** your data to any third party.
- Platform-side note: when you install or update the App through Microsoft Store, Microsoft processes Store-related account, purchase and (if you enable it) diagnostic data under its own privacy statement. The App does not take part in that process and cannot read that data.

## 7. Retention

- Settings and index snapshots remain on your device **until you delete them**; snapshots are refreshed or overwritten on later launches according to the cache lifetime (24 hours by default);
- The diagnostics log is appended to and **not cleaned automatically**; it is retained until you delete it manually;
- The App keeps no server-side copy, because no server-side storage exists.

## 8. Your controls

- In Settings you can disable the index cache, change the cache lifetime, change the traversal cap, disable autostart, and change or disable the hotkey;
- The "About" panel provides "open settings folder" and "open cache folder" buttons so you can inspect and clean these locations directly;
- You can quit the App from the system tray at any time;
- Deletion steps are in section 9.

## 9. Uninstall and data removal

Uninstalling the App does **not** automatically delete your settings, index snapshots or diagnostics log (they live in your user profile, not in the install directory). To remove everything:

1. Uninstall FileScoper through Microsoft Store or Settings > Apps;
2. Turn off "start with Windows" in Settings first, or manually delete the `FileScoper` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`;
3. Delete the folder `%APPDATA%\FileScoperRS` (settings);
4. Delete the folder `%LOCALAPPDATA%\FileScoperRS` (index snapshot cache);
5. Delete the file `%TEMP%\FileScoperRS_diagnostics.log` (diagnostics log);
6. If you used portable mode, delete the folders you set via `FILESCOPER_SETTINGS_DIR` / `FILESCOPER_CACHE_DIR`.

After these steps, no user data from the App remains on your device.

## 10. Children's privacy

The App is a general-purpose local system utility. It is not directed to children and does not knowingly collect personal information from children. Because the App collects and uploads no personal information, children using it transfer no data to the publisher or any third party. Parents or guardians with questions about local residual data can remove it as described in section 9.

## 11. Changes to this policy

- This policy is updated alongside App releases; the current version is published with the app package and on the Store product page;
- If a material change occurs (for example, a new category of data collection or a new network feature), we will state it clearly in the release notes and update the effective date and applicable version at the top of this document;
- Continued use of an updated version means you have read the updated policy.

## 12. Contact

For any question, request or complaint about this policy or the App's data handling, contact:

**Pony Run**
Email: **Pony_Run@126.com**

We will respond within a reasonable period (normally within 15 business days).

---

*This policy applies to FileScoper 1.0 and later versions unless a new policy is published for a later version. The Chinese version is authoritative; this English version is a reference translation.*
*（内容由AI生成，仅供参考）*
