---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 8b7693a517022b0fb68283102a31fdcf_d39faef3e52511f19db6525400638852
    ReservedCode1: YB399L5QhO6KwIrlWPpg3rNsIQJPVC3APwYL8m1DCJ0TEfiXW4ixe32lQngudfV1pWfNoYpTjgyJGvvlv9cUGuE2Jfq1KtTOofwlCccZ1XSwxFjmbsnTIJ0PRsLK3ppYh3RfQMH06vBaKaiCSNbm4A2LAiQrKxEXfHCeMR6xahnuNGFmF7WBCCSYmRk=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 8b7693a517022b0fb68283102a31fdcf_d39faef3e52511f19db6525400638852
    ReservedCode2: YB399L5QhO6KwIrlWPpg3rNsIQJPVC3APwYL8m1DCJ0TEfiXW4ixe32lQngudfV1pWfNoYpTjgyJGvvlv9cUGuE2Jfq1KtTOofwlCccZ1XSwxFjmbsnTIJ0PRsLK3ppYh3RfQMH06vBaKaiCSNbm4A2LAiQrKxEXfHCeMR6xahnuNGFmF7WBCCSYmRk=
---

# PrivPix Privacy Policy

**Effective date: 2026-11-21**
**Applies to: PrivPix 1.0**
**Publisher: Pony Run**
**Contact: Pony Run <Pony_Run@126.com>**

---

## 1. Overview

PrivPix (the "App") is an **offline, local-only** image processing tool for Windows offering image upscaling, face restoration and format conversion. All image processing happens on your own computer.

**In one sentence: your images never leave your machine. The App does not connect to the internet, does not upload images or any data, contains no telemetry or analytics SDK, and requires no account.**

This policy explains what data the App processes on your device, why, where it is stored, how long it is kept, and how you can control and delete it.

## 2. What we do not do

The App **does not**:

- access the internet while running, and does not send, upload or sync images, task information or any data to Pony Run or any third-party server;
- collect accounts, names, email addresses, location, biometric information (including facial features), advertising identifiers or device fingerprints;
- embed telemetry, event tracking, crash reporting or usage statistics;
- use your facial features or images for training, identification, matching or any model improvement;
- sell, rent or share any data for marketing purposes;
- show ads.

## 3. Data the App processes

### 3.1 Images you explicitly select

When you drop or pick an image, the image is written to the **local** input folder and handed to a local processing process; results are written to the **local** output folder. All communication in this chain occurs only over the loopback address `127.0.0.1` (between processes on the same machine) and never traverses an external network.

- Images are stored locally under a random name (10-character hexadecimal ID plus the original extension); the original filename is used only to build the output filename and for display;
- Processing reads pixel data, dimensions, colour profile (ICC) and EXIF metadata (used to auto-orient the image);
- In "convert" mode, if you keep the default "keep metadata" option, the source EXIF/ICC metadata is written into the output file; if you turn it off, the output carries no such metadata;
- Face restoration uses open-source model weights distributed with the App. **Face detection and restoration run entirely on your local CPU/GPU (DirectML).** No face recognition, no identity creation, no matching and no upload of facial features takes place.

### 3.2 Tasks and temporary data

Processing tasks are queued in memory; intermediate results, logs and temporary files are written to the local data folder (see section 4). Task IDs are randomly generated local identifiers used only to distinguish tasks within one session and contain no device or user identity.

### 3.3 Logs

The App writes runtime logs (startup information, version, author, single-instance detection, UI initialization errors, task exception stack traces, etc.) to a local log file for your own troubleshooting. Logs are **never uploaded automatically**.

### 3.4 Settings

Processing and UI options (output format, quality, keep-metadata, upscale factor, face-restore toggle, etc.) are used and stored locally for the session.

## 4. Where data is stored

| Data | Location | Purpose |
| --- | --- | --- |
| Uploaded source images | `%LOCALAPPDATA%\PrivPix\data\input` | Working copy of the image for this run |
| Processed results | `%LOCALAPPDATA%\PrivPix\data\output` | Output images for preview and saving |
| Temporary files | `%LOCALAPPDATA%\PrivPix\data\temp` | Intermediate processing data |
| Runtime log | `%LOCALAPPDATA%\PrivPix\data\privpix.log` | Local troubleshooting |
| Model weights (read-only resource) | `models\` inside the install directory | Shipped with the App; never written to |

- If the environment variable `PRIVPIX_DATA` is set, the data folder is relocated to the path you specify;
- When run from source, the data folder is `data\` inside the project directory;
- Resources inside the install directory are read-only and are not written during runtime.

## 5. Permissions and local networking

- While running, the App starts a local service that **listens only on the loopback address 127.0.0.1**, used for communication between the UI and the processing process. That port is not exposed to the internet and accepts no connections from other devices.
- The UI is rendered by the Microsoft Edge WebView2 component provided by Microsoft and governed by Microsoft's terms. Every page the App loads is a local resource and makes no external network requests.
- Reading the images you select requires ordinary file-read permission; writing outputs requires writing to the local folders above. No administrator rights are needed.

## 6. Network access (important)

- **Microsoft Store build**: open-source model weights are bundled inside the app package, so runtime operation is **fully offline**. The App makes no download requests.
- **Source / self-built development versions**: model weights are not distributed with the repository, so you must run the repository's `download_models.py` script yourself to fetch about 390 MB of open-source weights from `hf-mirror.com` or `huggingface.co`. That script is a separate action you choose to run, and the App itself is not running at that time; once the weights are present the App again works fully offline. If weights are missing, the App reports an error and **never downloads them automatically**.
- Platform-side note: when installing or updating through Microsoft Store, Microsoft processes Store-related account, purchase and (if you enable it) diagnostic data under its own privacy statement. The App does not take part in that process.

## 7. Third-party components

The App embeds and uses the following open-source components. All run locally and **receive and upload no data**:

| Component | Purpose | Licence |
| --- | --- | --- |
| RealESRGAN | Image super-resolution upscaling | BSD-3-Clause |
| GFPGAN | Face restoration | Apache-2.0 |
| YuNet | Face detection | MIT |
| ONNX Runtime (DirectML) | Local model inference | MIT |
| Microsoft Edge WebView2 | UI rendering | Microsoft terms |

Source builds additionally use open-source Python libraries (such as Pillow) for image decoding and encoding.

## 8. Third-party sharing

The App **does not share, transfer or sell** your images or data to any third party. The only conceivable exception is a legal obligation to disclose data, and such data resides only on your own device — the App holds no server-side copy that could be disclosed.

## 9. Retention

- Source images, outputs and temporary files stay on your device **until you delete them** (the UI provides a delete action) or clean the folders manually;
- The log file is appended to and **not cleaned automatically**; it is retained until you delete it;
- The App keeps no server-side copy, because no server-side storage exists.

## 10. Your controls

- Delete individual images/results in the UI, or clean the `input` / `output` / `temp` folders described in section 4;
- Choose whether to keep metadata when converting formats;
- Redirect the data folder to a location of your choice (for example an encrypted volume) via the `PRIVPIX_DATA` environment variable;
- Avoid feeding sensitive images to the App, or clean the folders immediately after use.

## 11. Uninstall and data removal

Uninstalling the App does **not** automatically delete the images and logs in your data folder (they live in your user profile, not in the install directory). To remove everything:

1. Uninstall PrivPix through Microsoft Store or Settings > Apps;
2. Delete the folder `%LOCALAPPDATA%\PrivPix` (including `input`, `output`, `temp` and `privpix.log`);
3. If you used `PRIVPIX_DATA` or ran from source, delete the corresponding data folder;
4. The model weights are removed together with the install directory and need no separate handling.

**Note**: the in-app delete action removes files permanently and does not send them to the Recycle Bin. Save a copy elsewhere first if you need to keep it.

## 12. Children's privacy

The App is a general-purpose local image processing tool. It is not directed to children and does not knowingly collect personal information from children, including images of children's faces. Because the App collects and uploads no data, children using it transfer no data to the publisher or any third party. Parents and guardians should avoid letting children process images containing personal privacy, and can remove local data as described in section 11.

## 13. Changes to this policy

- This policy is updated alongside App releases; the current version is published with the app package and on the Store product page;
- If a material change occurs (for example, a new network feature, a new category of data collection, or cloud processing), we will state it clearly in the release notes and update the effective date and applicable version at the top of this document;
- Continued use of an updated version means you have read the updated policy.

## 14. Contact

For any question, request or complaint about this policy or the App's data handling, contact:

**Pony Run**
Email: **Pony_Run@126.com**

We will respond within a reasonable period (normally within 15 business days).

---

*This policy applies to PrivPix 1.0 and later versions unless a new policy is published for a later version. The Chinese version is authoritative; this English version is a reference translation.*
*（内容由AI生成，仅供参考）*
