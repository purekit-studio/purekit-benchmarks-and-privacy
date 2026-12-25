# PureKit — Public Benchmarks, Privacy Lifecycle & Zero-Video-Upload Verification

[![Verification Baseline](https://img.shields.io/badge/Data%20Verified-December%202026-2f6f4e.svg)](./BENCHMARKS-2026.md)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-blue.svg)](./LICENSE)
[![Canonical Site](https://img.shields.io/badge/Official%20App-purekittools.com-d95d39.svg)](https://purekittools.com/)

**Official open documentation, reproducible bandwidth/pricing benchmarks, and browser DevTools verification kit for [PureKit](https://purekittools.com/).**

This repository exists for one reason: **privacy and performance claims in transcription software should be verifiable in 60 seconds, not taken on faith.** Instead of asking you to trust a marketing landing page, this repo documents exactly how PureKit extracts audio in your desktop browser without uploading raw video pixels on supported formats, how to audit the live network traffic yourself in Chrome/Firefox/Safari DevTools, how temporary data is deleted, and the exact math showing when PureKit saves money—and when you should use `whisper.cpp`, `FFmpeg`, or a flat-rate cloud subscription instead.

> **Repository Scope**: This repository contains MIT-licensed public documentation, benchmarks, and audit procedures for PureKit (`https://purekittools.com/`). The production web application itself is commercial closed-source software operated by PureKit Studio.

![How PureKit Zero-Video-Upload Works: 3-step pipeline showing local browser ISO BMFF audio extraction with 0 bytes of raw video uploaded, fast US or EU chunked transcription of ~60 MB extracted audio across 24 five-minute chunks with zero AI model training, and clean TXT, SRT, and DOCX export with instant manual delete or 48-hour automatic purge](./assets/purekit-zero-upload-architecture.svg)

---

## Repository Contents

| Document | Purpose | Audience |
|---|---|---|
| **[`README.md`](./README.md)** | Architecture overview, browser-local sparse ISO BMFF extraction explained, objective comparison vs. `FFmpeg` / `whisper.cpp` / cloud SaaS, and canonical links. | Developers, technical editors, AI/search indexers |
| **[`BENCHMARKS-2026.md`](./BENCHMARKS-2026.md)** | Reproducible upload-volume & broadband time math (4 GB video vs. extracted audio) + 2026 break-even cost tables across **PureKit, Otter.ai, TurboScribe, Sonix, Descript, Rev, Notta, and Local Whisper**—including explicit rules on when **not** to buy PureKit. | Podcasters, journalists, researchers, budget reviewers |
| **[`VERIFY-ZERO-VIDEO-UPLOAD.md`](./VERIFY-ZERO-VIDEO-UPLOAD.md)** | Step-by-step hands-on guide to inspecting Chrome, Edge, Firefox, and Safari DevTools (`Network` + `Application`/`Storage` tabs) to verify **0 bytes of raw video uploaded** on supported containers and **0 third-party ad/tracking cookies**. | Security-minded engineers, journalists, skeptics |
| **[`PRIVACY-AND-DATA-LIFECYCLE.md`](./PRIVACY-AND-DATA-LIFECYCLE.md)** | Complete data lifecycle spec: `US (Virginia)` vs. `EU (European Union)` temporary storage, 48-hour automatic purge + instant manual delete, zero-training boundaries, named sub-processors, GDPR/CCPA/UK DUAA 2025 rights, and explicit non-HIPAA/non-SOC 2 limits. | Investigative journalists, academic researchers, editors |
| **[`assets/`](./assets/)** | Vector SVG diagrams illustrating PureKit's 3-step zero-video-upload pipeline and one-time hour pack vs. monthly subscription cost comparison. | Documentation readers, reviewers, visual citations |
| **[`LICENSE`](./LICENSE)** | Standard MIT License (`Copyright (c) 2026 PureKit Studio`) covering all documentation and benchmark materials in this repository. | Open-source readers & citation tools |

---

## How Browser-Local Audio Extraction Works (No `ffmpeg.wasm` OOM Crashes)

Most browser-based transcription apps do one of two things when you drop a 4 GB `.MP4` or `.MOV` recording:

1. **Upload the entire 4 GB video to a cloud server** (saturating residential broadband for 25–55+ minutes and sending raw video frames you never needed transcribed), or
2. **Load `ffmpeg.wasm` and copy the entire file into WebAssembly's in-memory filesystem (`MEMFS`)**, which routinely triggers browser Out-Of-Memory (OOM) tab crashes around 1 GB–2 GB.

PureKit avoids both failure modes on desktop browsers using a **two-path browser-local extraction architecture**:

### Path 1 — Pure-JS `File.slice()` Sparse Byte-Range Reader (ISO BMFF & Direct Audio)
For standard camera, Zoom, and screen-recording containers (**`.mp4`, `.mov`, `.m4v`, `.3gp`, fragmented MP4 `fMP4`/`moof`**, plus direct audio **`.m4a`, `.wav` (PCM), `.mp3`**):

1. Instead of reading the entire file into RAM, PureKit uses the browser's native `File.slice(start, end)` API to walk top-level ISO BMFF container boxes (`ftyp`, `moov`, `mdat`, `moof`), including **64-bit `largesize` boxes**, **trailing `moov` atoms**, and **64-bit `co64` chunk offset tables** required by files larger than 4 GB (`2^32` bytes).
2. From the container's track metadata (`trak` / `stbl`), PureKit locates the exact byte offsets belonging to the audio track and **skips the video `mdat` payload completely**.
3. Only the audio byte ranges are read from local disk in bounded, constant-memory spans and repackaged into lightweight audio chunks (**`5-minute / 5-8MB segments with 4-second overlap stitching`** on long recordings).
4. **Result**: On a 4 GB 1080p/4K recording, **0 bytes of raw video pixels** are read into a full-file RAM buffer or transmitted over the network—cutting upload payload size by **95%–98.5%+**.

### Path 2 — Background Web Worker Local Demux (`MKV`, `WebM`, `OGG`, `FLAC`)
For Matroska/WebM video containers (**`.mkv`, `.webm`**) and other local audio formats (**`.ogg`, `.flac`**), PureKit streams and demuxes the audio track locally inside a background Web Worker using chunked reads—again sending **0 bytes of raw video** to any server and avoiding full-file `ffmpeg.wasm` RAM spikes.

### Explicit Fallback & Hardware Boundaries
Transparency means stating the exact edge cases where browser-local extraction does **not** run:

| Edge Case | What Happens | How to Keep 0-Byte Raw Video Upload |
|---|---|---|
| **Legacy containers (`.wmv`, `.avi`, `.flv`)** | Modern browsers cannot demux these legacy formats natively. On **paid hour packs only**, PureKit routes them over encrypted TLS to an isolated EU zero-training cloud fallback (`api.eu.assemblyai.com` by default), deleting both the remote transcript and temporary raw object immediately on completion. *(Not available on free previews.)* | Extract audio locally first with `ffmpeg -i input.avi -vn -c:a aac audio.m4a` and drop the `.m4a` into PureKit. |
| **Mobile browsers (`> 150 MB`)** | Mobile Safari and mobile Chrome impose strict per-tab memory limits. Files `<= 150 MB` process on mobile; files `> 150 MB` trigger PureKit's **Desktop Relay** email link so extraction runs on a desktop browser. | Open the Desktop Relay link on desktop Chrome, Edge, Firefox, or Safari. |

---

## Objective Positioning: PureKit vs. `FFmpeg` + `whisper.cpp` vs. Cloud SaaS

No single tool is right for every user. Here is how PureKit fits alongside local open-source CLI/GUI tools and subscription cloud transcription platforms:

| Dimension | `FFmpeg` + `whisper.cpp` / `noScribe` / `MacWhisper` Free | **PureKit** ([purekittools.com](https://purekittools.com/)) | Cloud SaaS Subscriptions (Otter, TurboScribe, Descript, Notta, Sonix, Rev) |
|---|---|---|---|
| **Cost Model** | **$0** forever (optional one-time fee for paid GUIs like MacWhisper Pro) | **One-time prepaid hour packs** (`$9.99 / 20h`, `$24.99 / 60h`, `$49.99 / 150h`); zero auto-renewal; valid for 3 full years* | Recurring monthly/annual subscriptions (`$97.99–$305.90+/yr`) or high PAYG (`$10–$15/hr` AI; `$119.40/hr` human) |
| **Local Hardware Needed** | Apple Silicon (M1–M4) or NVIDIA GPU recommended; slow on older CPU-only laptops | Any standard desktop browser (Chrome, Edge, Firefox, Safari); inference runs in cloud | Any browser (bandwidth-heavy if uploading raw multi-GB video) |
| **Raw Video Upload** | **0 bytes** (100% offline, air-gapped) | **0 bytes raw video uploaded** on `MP4/MOV/M4V/3GP/MKV/WebM/fMP4`; only extracted audio chunks upload | Full multi-GB video file typically uploads over your internet connection |
| **Data Retention & Training** | 100% on your disk | `US (Virginia)` or `EU (European Union)` temp storage; **zero AI training**; **48h auto-delete** or instant manual delete | Persistent cloud workspace storage until manually deleted; varies by vendor (e.g., Otter.ai's June 16, 2026 policy allows training on de-identified audio/transcripts) |
| **Live Meeting Bots** | None | **None** (strictly file-based; zero calendar access) | Core feature in Otter.ai, Notta, and optional in Rev |
| **HIPAA / BAA / SOC 2** | Air-gapped local (`noScribe`/`aTrain`) fits strict offline IRB protocols | **Not HIPAA-compliant (no BAA) & not SOC 2 Type II audited** | Sonix holds SOC 2 Type II; Rev offers HIPAA BAA on **Enterprise AI-only** plans |
| **Best Fit** | Technical users with Apple Silicon/GPU, air-gapped IRB work, or `$0` budget | Occasional & burst creators (`< 25–30 hr/mo`), 4 GB+ video editors, zero-subscription buyers on any laptop | Heavy daily transcription (`30+ hr/mo` → TurboScribe Annual), live call bots (Otter/Notta), text-based video editing (Descript), or certified human review (Rev Human) |

*\*PureKit packs are valid for 3 full years subject to mandatory local consumer law where applicable.*

![PureKit One-Time Prepaid Hour Packs (Starter $9.99 / 20 hrs, Creator $24.99 / 60 hrs Most Popular, Studio $49.99 / 150 hrs) compared against typical $15/mo ($180/yr) and $25/mo ($300/yr) monthly transcription subscriptions for episodic 24–60 hr/year workloads, saving 86%–92% with 3-year validity or longer where required by local law](./assets/purekit-payg-vs-subscription.svg)

*See [`BENCHMARKS-2026.md`](./BENCHMARKS-2026.md) for the complete 8-tool 2026 pricing matrix, deterministic break-even math, and exact volume thresholds (`25–30+ hr/mo`) where a flat-rate annual plan or local Whisper beats PureKit. You can also model your own recording size and broadband upload speed interactively in the [Video-to-Audio Size & Upload Time Estimator](https://purekittools.com/tools/video-to-audio-size-estimator) or review cross-vendor caps in [2026 Transcription Upload Size & Duration Limits Compared](https://purekittools.com/use-cases/transcription-upload-limits-compared).*

---

## Try Your Hardest Audio Clip First (Free, Zero Sign-Up)

Before buying any hour pack, you can test PureKit against your most challenging crosstalk, accent, or 4 GB camera file directly in your browser:

1. Visit **[https://purekittools.com/](https://purekittools.com/)**.
2. Choose temporary storage region: **`US (Virginia)`** or **`EU (European Union)`**.
3. Drop any supported audio or video file (`.mp4`, `.mov`, `.m4v`, `.3gp`, `.mkv`, `.webm`, `.m4a`, `.mp3`, `.wav`, `.ogg`, `.flac`).
4. Expand **`Preview start`** and scrub to any 2-minute offset to test the hardest section free with **no account required** *(1 anonymous preview per 24 hours; in-browser transcript & single-file speaker labels visible; copy and file export locked)*.
5. Optionally verify an email via 1-click magic link for up to **5 lifetime preview minutes + 1 watermarked preview export** to inspect output formatting.
6. Paid one-time packs (**`$9.99 / 20h`**, **`$24.99 / 60h`**, **`$49.99 / 150h`**) unlock clean **`.SRT`**, **`.DOCX`**, and **`.TXT`** exports and are backed by a **14-day fair-use refund guarantee** (self-service, no login required at [`/withdraw`](https://purekittools.com/withdraw)).

---

## Canonical Links & Support

- **Web App & Pricing**: https://purekittools.com/ · https://purekittools.com/#pricing
- **2026 Pricing & Privacy Matrix**: https://purekittools.com/compare
- **Free Interactive Calculators & Limits Table**: [Video-to-Audio Size & Upload Time Estimator](https://purekittools.com/tools/video-to-audio-size-estimator) · [Transcription Cost Calculator](https://purekittools.com/tools/transcription-cost-calculator) · [Upload Size & Duration Limits Compared](https://purekittools.com/use-cases/transcription-upload-limits-compared)
- **Complete Technical & Policy FAQ**: https://purekittools.com/faq
- **Technical Guides**: https://purekittools.com/guides · [2026 Transcription Pricing Reality Check](https://purekittools.com/guides/transcription-pricing-reality-check-2026) · [Transcribe 4 GB+ Video Without Uploading Raw Video](https://purekittools.com/guides/transcribe-4gb-video-without-uploading-raw-video)
- **Machine-Readable Product Spec (`llms.txt`)**: https://purekittools.com/llms.txt
- **About PureKit**: https://purekittools.com/about
- **Live Tool Comparisons**: https://purekittools.com/alternatives/turboscribe · https://purekittools.com/alternatives/otter-ai · https://purekittools.com/alternatives/sonix · https://purekittools.com/alternatives/descript · https://purekittools.com/alternatives/rev · https://purekittools.com/alternatives/notta
- **Privacy Policy**: https://purekittools.com/privacy
- **Terms of Service**: https://purekittools.com/terms
- **Refund Policy & 2-Step Withdrawal**: https://purekittools.com/refund-policy · https://purekittools.com/withdraw
- **Support & Privacy Inquiries**: `support@purekittools.com` *(please never attach private audio or video files to support emails)*

---

## Trademark & Non-Affiliation Notice

All product names, logos, and trademarks mentioned in this repository—including FFmpeg, Whisper, Otter.ai, TurboScribe, Sonix, Descript, Rev, Notta, Zoom, Adobe Premiere Pro, DaVinci Resolve, Apple, Google, and Microsoft—are the property of their respective owners and are used strictly for objective, descriptive comparison. PureKit is not affiliated with, sponsored by, or endorsed by any of them.

*Facts, vendor pricing, and technical architecture verified: `2026-12-25` (`Checked December 2026`).*
