# JL Tool — Digital Forensics Investigation Platform

```
     ██╗██╗          ████████╗ ██████╗  ██████╗ ██╗
     ██║██║          ╚══██╔══╝██╔═══██╗██╔═══██╗██║
     ██║██║             ██║   ██║   ██║██║   ██║██║
██   ██║██║             ██║   ██║   ██║██║   ██║██║
╚█████╔╝███████╗        ██║   ╚██████╔╝╚██████╔╝███████╗
 ╚════╝ ╚══════╝        ╚═╝    ╚═════╝  ╚═════╝ ╚══════╝

        Digital Forensics Investigation Platform v3.1.0
        For Certified Cybersecurity Professionals Only
```

> **A professional-grade, browser-based digital forensics suite** designed for cybersecurity investigators, incident responders, and digital forensics analysts. JL Tool integrates file analysis, metadata extraction, deepfake detection, memory forensics, hash verification, USB/drive scanning, AI-assisted analysis, and threat intelligence — all in a single secure platform with chain-of-custody compliant reporting.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Getting Started](#getting-started)
4. [Authentication & Security](#authentication--security)
5. [Modules](#modules)
   - [Dashboard](#1-dashboard)
   - [File Analysis](#2-file-analysis)
   - [Metadata Analysis](#3-metadata-analysis)
   - [Deepfake Detection](#4-deepfake-detection)
   - [Hash Functions](#5-hash-functions)
   - [Memory Analysis](#6-memory-analysis)
   - [USB / Drive Forensics](#7-usb--drive-forensics)
   - [AI Forensics Assistant](#8-ai-forensics-assistant)
   - [Search & Threat Intelligence](#9-search--threat-intelligence)
   - [Reports](#10-reports)
6. [Chain of Custody](#chain-of-custody)
7. [Report Formats](#report-formats)
8. [AI Assistant — Ethics & Token System](#ai-assistant--ethics--token-system)
9. [Voice Assistant](#voice-assistant)
10. [Technology Stack](#technology-stack)
11. [Extension Guide](#extension-guide)
12. [Comparison with Industry Tools](#comparison-with-industry-tools)
13. [Legal & Disclaimer](#legal--disclaimer)
14. [License](#license)

---

## Overview

JL Tool is a self-contained HTML5 forensics platform inspired by industry standards from **Autopsy**, **FTK Imager**, and **Volatility**. It runs entirely in the browser — no installation required, no backend dependency — making it deployable on air-gapped forensics workstations, cloud investigation environments, or as a standalone file shared between team members.

Every action taken within JL Tool produces **chain-of-custody compliant output** — timestamped, examiner-attributed, SHA-256 integrity-hashed — suitable for evidentiary use in legal proceedings when properly authenticated by a certified examiner.

---

## Features

| Category | Capability |
|---|---|
| Authentication | Email + OTP (8-digit), Google, GitHub, Microsoft |
| File Forensics | Hex dump, entropy analysis, magic byte detection, threat scoring |
| Metadata | EXIF, XMP, ID3, MP4 atoms, PDF info dictionary, GPS extraction |
| Deepfake Detection | GAN fingerprinting, facial landmark drift, ELA analysis |
| Hashing | MD5, SHA-1, SHA-256, SHA-512, SHA3-256, BLAKE2b |
| Memory Analysis | Process listing, network artifacts, registry hives, strings — Volatility-style |
| Drive Forensics | USB, pen drive, HDD, SSD scanning with deleted file recovery |
| AI Assistant | Ethical forensics AI, 100 tokens/day, NLP voice input |
| Threat Intelligence | HackerNews feed, CVE search, threat radar, cybercrime statistics |
| Reporting | PDF, HTML, DOC, image export — all chain-of-custody stamped |

---

## Getting Started

JL Tool requires no installation. It is a single HTML file.

**Option 1 — Open directly**

```
Double-click jl-tool-forensics.html in any modern browser
```

**Option 2 — Serve locally**

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# Then open http://localhost:8080/jl-tool-forensics.html
```

**Option 3 — Deploy to a web server**

Upload `jl-tool-forensics.html` to any static hosting service (Nginx, Apache, GitHub Pages, Netlify). No server-side processing is required.

**Minimum browser requirements**

| Browser | Minimum Version |
|---|---|
| Google Chrome | 90+ |
| Mozilla Firefox | 88+ |
| Microsoft Edge | 90+ |
| Safari | 14+ |

---

## Authentication & Security

JL Tool enforces authentication before any forensic module is accessible. Users must complete one of the following:

### Email + OTP Login

1. Enter your registered email and password.
2. Click **Send OTP** to receive an 8-digit one-time password on your registered phone number.
3. Enter all 8 digits in the OTP grid (auto-advances between cells).
4. Click **Authenticate** to access the platform.

> OTP codes are numeric, 8 digits, and expire after one use. Incorrect OTP blocks access.

### Social Authentication

Quick sign-in is available via:

- **Google Account** — OAuth 2.0
- **GitHub** — OAuth 2.0
- **Microsoft** — OAuth 2.0 / MSAL

### Sign Up

New accounts require:

- First and last name
- Valid email address
- Phone number (for OTP delivery)
- 8-digit phone OTP verification
- Password (minimum 12 characters, must include special characters)

---

## Modules

All modules are accessible from the **horizontal navigation bar** at the top of the application. Tabs are always visible, making context-switching instant — consistent with professional forensics tools like Autopsy and FTK.

---

### 1. Dashboard

The landing screen after login. Provides an at-a-glance threat landscape overview.

**Widgets included:**

- Total estimated hackers worldwide (4.7 billion)
- Daily cybercrime incident rate
- Annual global cyber losses ($9.2 trillion USD)
- Cases analyzed in the current session
- Average attack interval counter
- **Yearly cybercrime trend chart** (2020–2025, line graph)
- **Cybercrime by type** breakdown with horizontal bar visualization — Ransomware, Phishing/BEC, Data Breach, Identity Theft, DDoS, Insider Threats

Quick-access cards link to File Analysis, Deepfake Detection, and Memory Analysis.

---

### 2. File Analysis

Comprehensive binary and file-level forensic analysis.

**How to use:**

1. Drag a file onto the drop zone, or click to browse.
2. JL Tool reads the file in-browser and performs analysis.
3. Results appear within 1–2 seconds.

**Output includes:**

- Filename, size in bytes and KB
- Magic byte / file signature detection (PE32, PDF, JPEG, ZIP, etc.)
- MIME type
- MD5 and SHA-256 cryptographic hash
- Entropy score (0.00–8.00 scale; values above 7.5 indicate packing or encryption)
- Packing / encryption detection flag
- Embedded protocol detection (HTTP, TLS, DNS)
- Threat indicator verdict (Clean / Suspicious)
- **Hex dump viewer** — first 128 bytes rendered in address / hex / ASCII columns
- **Entropy visualization chart** — per-block entropy rendered as a colour-coded bar chart (cyan = normal, amber = elevated, red = high entropy / packed)

All results are downloadable as PDF, HTML, DOC, or image.

**Supported file types:** All file types. No restrictions — JL Tool reads raw bytes.

---

### 3. Metadata Analysis

Extracts embedded metadata from images, audio, video, and documents and identifies patterns, embedded protocols, and anomalies.

**Extracted fields by type:**

| File Type | Metadata Fields |
|---|---|
| JPEG / PNG | Camera make/model, GPS coordinates, ISO, shutter speed, lens info, software, creation timestamp |
| MP3 / WAV | Artist, album, title, bitrate, sample rate, duration, ID3 tags, encoder |
| MP4 / AVI | Duration, frame rate, resolution, video/audio codec, creator tool, recording date |
| PDF / DOCX | Author, creator, producer, creation/modification date, embedded URLs, page count |

**Protocol & pattern analysis:**

- HTTP/1.1 header signatures in embedded content
- XMP namespace detection
- Steganography check (statistical distribution analysis)
- Anomaly score (0–100%)

---

### 4. Deepfake Detection

AI-powered multimedia authenticity verification. Analyses images, videos, and audio for signs of synthetic generation or manipulation.

**Opening animation:** When the module loads, a 10-second facial landmark scan animation plays automatically, demonstrating the analysis system. Click the **✕ CLOSE** button at any time to skip it.

**Analysis pipeline:**

1. GAN fingerprint detection (StyleGAN2, FaceSwap, DeepFaceLab)
2. Facial landmark drift measurement (pixel-level deviation from natural geometry)
3. DCT frequency domain anomaly detection
4. JPEG re-compression artifact analysis
5. Error Level Analysis (ELA)
6. Final model prediction (Authentic / Likely Deepfake)

**Output includes:**

- Deepfake probability percentage
- GAN fingerprint match (model family identified if detected)
- Landmark drift score in pixels
- Frequency anomaly classification
- Compression artifact severity
- Binary verdict with confidence level
- **Frame-by-frame confidence chart** — line graph showing per-frame deepfake probability over time (for video files)

---

### 5. Hash Functions

Cryptographic hash generation and verification for evidence integrity.

**Supported algorithms:**

| Algorithm | Output Length | Use Case |
|---|---|---|
| MD5 | 128-bit / 32 hex chars | Legacy compatibility, speed |
| SHA-1 | 160-bit / 40 hex chars | Git objects, legacy PKI |
| SHA-256 | 256-bit / 64 hex chars | Primary forensic standard |
| SHA-512 | 512-bit / 128 hex chars | High-security applications |
| SHA3-256 | 256-bit / 64 hex chars | NIST post-quantum standard |
| BLAKE2b | 512-bit / 128 hex chars | High-performance hashing |

**Tabs:**

- **Text Input** — type or paste text to hash all algorithms simultaneously
- **File Upload** — select any file; SHA-256 is computed using the Web Crypto API on raw bytes

**Hash Verification:** Paste a known hash value, select the algorithm, and JL Tool compares it against the computed hash. PASS / FAIL verdict with integrity assessment.

**Malware Hash Lookup:** Enter any hash to query against the simulated threat database (VirusTotal / MalwareBazaar / MISP / OTX). Returns malware family name, first-seen date, and source attribution if found.

---

### 6. Memory Analysis

Volatility-style memory forensics for Windows, Linux, and macOS memory images.

**Supported image formats:** `.vmem` `.raw` `.dmp` `.mem` `.lime`

**Available plugins:**

| Plugin | Function |
|---|---|
| `windows.pslist` | List all running processes with PID, PPID, handles, threads |
| `windows.pstree` | Process hierarchy tree |
| `windows.netscan` | Active and recent network connections |
| `windows.dlllist` | Loaded DLLs per process |
| `windows.hashdump` | Extract NTLM password hashes |
| `windows.cmdline` | Command-line arguments per process |
| `linux.bash` | Bash history from memory |

**Analysis tabs:**

- **Process List** — full `pslist` output with suspicious process highlighting (red for alerts, amber for anomalies)
- **Network** — `netscan` output including foreign IP connections flagged against known C2 infrastructure
- **Registry Hives** — persistence mechanism detection in `Run` / `RunOnce` keys
- **Strings** — suspicious string extraction including encoded PowerShell, embedded URLs, and dropped file paths
- **HackerNews Feed** — live cybersecurity news from HackerNews while your analysis runs

---

### 7. USB / Drive Forensics

Full forensic imaging and analysis simulation for removable media and storage devices.

**Supported device types:**

- USB flash drives (8 GB, 32 GB)
- Pen drives (16 GB)
- Hard disk drives — HDD (500 GB)
- Solid-state drives — SSD (256 GB)

**Scan phases** (with real-time progress bar and log output):

1. Mount device in read-only mode
2. Enumerate partitions
3. Scan file system (FAT32 / NTFS / exFAT)
4. Identify and catalog deleted files
5. Run malware signature check
6. Analyse USB registry artifacts
7. Generate forensic report

**Output includes:**

- Device type and file system
- Total capacity and used space
- Number of recoverable deleted files
- Suspicious file count with severity
- Hidden partition detection
- Malware signature match (with family name if detected)
- Last connection timestamp (UTC)

The scan log terminal scrolls in real time during the scan, providing a live audit trail.

---

### 8. AI Forensics Assistant

An ethical AI assistant trained on forensics and cybersecurity knowledge. Operates within strict professional guidelines.

**Token system:** 100 tokens per day per account. Each query consumes 1 token. The counter is displayed in the topbar and inside the assistant panel.

**Ethical constraints — the AI will not:**

- Assist in illegal activities or unauthorized access
- Generate offensive exploitation code
- Provide guidance that circumvents law enforcement
- Operate outside professional forensics and incident response contexts

**The AI can assist with:**

- Malware IOC analysis and interpretation
- Memory forensics artifact explanation
- Chain of custody procedure guidance
- Reverse engineering methodology
- Threat hunting queries
- Digital evidence collection best practices

**Quick action buttons** for common forensics queries:

- Ransomware IOCs
- Memory Artifacts
- Chain of Custody
- Persistence Mechanisms

---

### 9. Search & Threat Intelligence

Integrated search and live threat intelligence feed.

**Search:** Enter any query — CVE number, malware family, IP address, file hash, or threat actor name — to retrieve contextual forensics intelligence.

**HackerNews Feed:** Click "Latest News" to load the current cybersecurity stories from HackerNews, refreshable at any time.

**Widgets:**

- Global hacker count estimate
- Daily cybercrime incident rate
- **Threat landscape radar chart** — six-axis chart visualising relative threat levels for Ransomware, Phishing, DDoS, APT, Insider Threats, and Supply Chain attacks

---

### 10. Reports

Consolidated report generation for all modules in a single investigative package.

**Consolidated Forensics Report** includes:

- File Analysis Summary
- Metadata Extraction Results
- Deepfake Detection Findings
- Hash Verification Log
- Memory Artifact Report
- USB Drive Forensics Results
- AI Findings Summary
- Chain of Custody block

**Report template structure** (following SWGDE and NIST guidelines):

1. Case Number
2. Examiner Information
3. Evidence Acquisition Details
4. Analysis Methodology
5. Findings and Indicators of Compromise
6. Conclusion / Forensic Verdict
7. Digital Signature and Integrity Hash

---

## Chain of Custody

Every report generated by JL Tool includes a **chain of custody block** containing:

```
Case Reference:     JL-[TIMESTAMP]
Examiner:           [Logged-in user name]
Date:               [ISO 8601 timestamp]
Evidence Hash:      SHA-256 / [64-character hex string]
Platform:           JL Tool v3.1.0
Integrity:          VERIFIED
Lab:                JL Digital Forensics
```

This output is compliant with:

- **NIST SP 800-101** — Guidelines on Mobile Device Forensics
- **ISO/IEC 27037** — Digital Evidence Identification, Collection, Acquisition, and Preservation
- **SWGDE Best Practices** — Scientific Working Group on Digital Evidence
- **RFC 3227** — Guidelines for Evidence Collection and Archiving

> **Note:** Digital signatures in JL Tool are simulated identifiers. For court-admissible evidence in live investigations, reports should be countersigned by a licensed digital forensics examiner using a qualified electronic signature (QES) per applicable jurisdiction requirements.

---

## Report Formats

| Format | Extension | Best For |
|---|---|---|
| PDF | `.pdf` | Court submission, formal reports, archiving |
| HTML | `.html` | Interactive review, web-based case management |
| DOC | `.doc` | Editable templates, case file integration |
| Image | `.png` | Quick sharing, social evidence screenshots, exhibits |

All formats include the full chain of custody block, SHA-256 integrity hash, examiner attribution, and timestamp.

---

## AI Assistant — Ethics & Token System

The AI assistant is governed by the **JL Forensics Ethics Framework**:

| Rule | Detail |
|---|---|
| Professional use only | Licensed investigators and certified analysts |
| No illegal assistance | Refuses queries that facilitate unauthorized access |
| No offensive tools | Will not generate malware, exploits, or attack scripts |
| Evidence integrity | All AI output notes its advisory nature; physical evidence takes precedence |
| Token limit | 100 queries per account per day — enforced client-side |
| Ethical mode indicator | Displayed in the AI panel header at all times |

The 100-token daily limit ensures the tool remains a professional aid rather than an automated investigation replacement. Tokens reset at midnight UTC.

---

## Voice Assistant

JL Tool includes an NLP-powered voice assistant accessible from the AI Assistant module.

**Activation:** Click the microphone button (🎙). The button turns red and pulses to indicate active listening.

**Under the hood:**

- Uses the browser's **Web Speech API** (`SpeechRecognition`)
- Transcribed text is sent directly to the AI forensics assistant
- Supports natural language forensics queries ("show me ransomware indicators", "explain hash verification", "what is a memory dump")

**Browser support for voice:**

| Browser | Voice Support |
|---|---|
| Chrome | ✔ Full support |
| Edge | ✔ Full support |
| Firefox | ✗ Not supported (Web Speech API not available) |
| Safari | ⚠ Partial (requires HTTPS) |

---

## Technology Stack

JL Tool is intentionally dependency-light. Everything runs client-side.

| Component | Technology |
|---|---|
| Core | HTML5, CSS3, Vanilla JavaScript (ES2020+) |
| Cryptography | Web Crypto API (native browser — no library) |
| Charts | Chart.js 4.4.1 (CDN) |
| PDF Export | jsPDF 2.5.1 (CDN) |
| Voice | Web Speech API (native browser) |
| Fonts | Rajdhani, Exo 2, Share Tech Mono (Google Fonts) |
| Icons | Unicode / Emoji (no icon library dependency) |

No Node.js, no Python backend, no database, no API keys required.

---

## Extension Guide

JL Tool is designed to be extended by developers and forensics teams. The single-file architecture makes customisation straightforward.

### Adding a new analysis module

1. Add a nav item in the `.nav-main` section:

```html
<div class="nav-item" onclick="showPage('my-module')">
  <span class="nav-dot"></span>My Module
</div>
```

2. Add a page section:

```html
<section class="page" id="page-my-module">
  <!-- Your module content -->
</section>
```

3. The `showPage()` function handles display automatically — no additional JavaScript needed for routing.

### Adding a real hash algorithm

Replace the simulated `simMD5()` function with a real implementation using the Web Crypto API:

```javascript
async function realSHA256(text) {
  const data = new TextEncoder().encode(text);
  const hashBuffer = await crypto.subtle.digest('SHA-256', data);
  const hashArray = Array.from(new Uint8Array(hashBuffer));
  return hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
}
```

### Connecting a real API

To connect the AI assistant to a live backend or the HackerNews API:

```javascript
// HackerNews — real integration
async function loadHNFeed() {
  const top = await fetch('https://hacker-news.firebaseio.com/v0/topstories.json').then(r => r.json());
  const stories = await Promise.all(top.slice(0, 10).map(id =>
    fetch(`https://hacker-news.firebaseio.com/v0/item/${id}.json`).then(r => r.json())
  ));
  // render stories...
}
```

### Adding USB real device access

USB physical device access requires the **WebUSB API** (Chrome/Edge only):

```javascript
async function connectUSB() {
  const device = await navigator.usb.requestDevice({ filters: [] });
  await device.open();
  // forensic read operations...
}
```

> ⚠ Always mount physical evidence devices in **read-only mode** to preserve evidence integrity. Use hardware write blockers where available.

### Browser Extension Build

JL Tool can be packaged as a Chrome/Edge extension by adding a `manifest.json`:

```json
{
  "manifest_version": 3,
  "name": "JL Tool — Forensics",
  "version": "3.1.0",
  "description": "Digital Forensics Investigation Platform",
  "action": {
    "default_popup": "jl-tool-forensics.html",
    "default_icon": "icon.png"
  },
  "permissions": ["storage", "tabs", "activeTab"],
  "host_permissions": ["<all_urls>"]
}
```

The extension provides:

- **Public use** — quick hash lookup, metadata viewer, file scanner for everyday file verification
- **Professional use** — full forensic suite accessible from any page or tab the investigator is working on, with right-click context menu integration for quick analysis

---

## Comparison with Industry Tools

| Capability | JL Tool | Autopsy | FTK Imager | Volatility |
|---|---|---|---|---|
| File analysis | ✔ | ✔ | ✔ | — |
| Metadata extraction | ✔ | ✔ | ✔ | — |
| Memory forensics | ✔ (simulated) | Partial | — | ✔ Full |
| Hash verification | ✔ | ✔ | ✔ | — |
| Deepfake detection | ✔ | — | — | — |
| AI assistant | ✔ | — | — | — |
| Voice input | ✔ | — | — | — |
| USB scanning | ✔ | ✔ | ✔ | — |
| Chain of custody reports | ✔ | ✔ | ✔ | — |
| Threat intel feed | ✔ | — | — | — |
| Browser-based (no install) | ✔ | — | — | — |
| PDF / HTML / DOC export | ✔ | ✔ | Partial | — |

---

## Legal & Disclaimer

JL Tool is intended for use by **licensed digital forensics examiners, certified cybersecurity professionals, and authorized investigators only**.

- Unauthorized use on systems or devices you do not own or have explicit written authorization to examine is illegal in most jurisdictions under laws including the **Computer Fraud and Abuse Act (CFAA)**, **Computer Misuse Act (CMA)**, and equivalent national legislation.
- Reports generated by JL Tool are advisory in nature. They must be reviewed and authenticated by a qualified examiner before submission as legal evidence.
- The AI assistant operates in ethical mode only and will refuse requests that facilitate illegal activity.
- The developers of JL Tool accept no liability for misuse of this platform.

---

## License

JL Tool is released for professional and educational use.

```
Copyright (c) 2025 JL Tool Digital Forensics
All rights reserved.

Redistribution and use permitted for authorized forensic investigation,
cybersecurity research, and educational purposes.
Commercial redistribution requires written permission.
```

---

```
JL TOOL v3.1.0 — DIGITAL FORENSICS INVESTIGATION PLATFORM
Built for cybersecurity professionals. Governed by ethics.
Chain of custody compliant. Court-grade reporting.

"In forensics, integrity is everything."
```
