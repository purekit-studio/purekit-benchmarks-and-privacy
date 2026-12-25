# 2026 Transcription Bandwidth & Break-Even Benchmarks

- **Fact & Pricing Verification Date**: `2026-12-25` (`Checked December 2026`)
- **Canonical Reference**: https://purekittools.com/compare
- **Methodology**: Deterministic network transfer arithmetic (decimal `GB = 10^9 bytes` and binary `GiB = 2^30 bytes` explicitly separated) + public vendor pricing pages checked December 2026 (month-to-month billing separated from upfront annual billing).

This benchmark sheet answers two practical engineering and budgeting questions with transparent math:
1. **How much upload bandwidth and time does browser-local audio extraction actually save on multi-gigabyte video recordings?**
2. **At what monthly transcription volume does a one-time prepaid hour pack beat a recurring subscription—and at what exact crossover point should you NOT choose PureKit?**

---

## Part 1 — Upload Payload & Broadband Transfer Benchmarks

Traditional cloud transcription sites upload your entire video container (`MP4`/`MOV`/`MKV`) over your residential upload link before stripping the audio server-side. PureKit extracts the audio track inside your desktop browser first (`File.slice()` sparse ISO BMFF parsing for `MP4/MOV/M4V/3GP/fMP4`; Web Worker local demux for `MKV/WebM`) and uploads only **`5-minute / 5-8MB segments with 4-second overlap stitching`**.

### 1.1 Exact Payload Reduction Formula

Typical 1080p/4K camera, Zoom, or OBS recordings allocate **95%–99%** of container bytes to video frames (`H.264`/`HEVC`/`ProRes`) and only **1%–5%** to the audio track (commonly 64–128 kbps mono/stereo AAC or Opus, roughly `28–58 MB` per hour of speech).

```text
Transfer Time (seconds) = (File Size in Bytes × 8) / (Upload Speed in bits/sec)
```

*(Theoretical wire time before ~5%–10% TLS/HTTP/TCP overhead and ISP jitter. Real-world upload times are slightly longer, which widens the gap further against multi-gigabyte video uploads.)*

### 1.2 4 GB Video Recording vs. Browser-Extracted Audio (Reproducible Math)

Scenario: A **2-hour 1080p interview or podcast video** stored as a **`4.0 GB` decimal** (`4,000,000,000 bytes`, `4.0 GiB` binary = `4,294,967,296 bytes`) `.MP4`/`.MOV` file whose extracted speech audio track is **`60 MB`** decimal (`480 Mbit`, equivalent to ~67 kbps mono AAC; `24` five-minute segments at **`~2.5 MB`** per segment).

| Residential Upload Bandwidth | Traditional Cloud Upload (`4.0 GB` dec / `4.0 GiB` bin raw video) | PureKit Browser-Local Extraction (`60 MB` extracted audio only; **0 bytes raw video**) | Upload Bytes Saved | Time Saved (Raw Transfer) |
|---|---|---|---|---|
| **10 Mbps** (typical US/EU cable upload) | `53m 20s` (`4.0 GB`) / `57m 16s` (`4.0 GiB`) | **`48 seconds`** *(~2.0s per 5-min segment)* | **`3.94 GB` (`98.5%`)** | **~52.5 minutes** |
| **20 Mbps** (standard broadband upload) | `26m 40s` (`4.0 GB`) / `28m 38s` (`4.0 GiB`) | **`24 seconds`** *(~1.0s per 5-min segment)* | **`3.94 GB` (`98.5%`)** | **~26.3 minutes** |
| **50 Mbps** (fast cable / entry fiber) | `10m 40s` (`4.0 GB`) / `11m 27s` (`4.0 GiB`) | **`9.6 seconds`** *(~0.4s per 5-min segment)* | **`3.94 GB` (`98.5%`)** | **~10.5 minutes** |
| **100 Mbps** (mid-tier fiber) | `5m 20s` (`4.0 GB`) / `5m 44s` (`4.0 GiB`) | **`4.8 seconds`** *(~0.2s per 5-min segment)* | **`3.94 GB` (`98.5%`)** | **~5.25 minutes** |

### 1.3 Scaling Across Real-World Recording Sizes (at 20 Mbps Upload)

| Recording Profile | Typical Raw Video Size | Typical Extracted Audio Payload | Traditional Upload Time (`@20 Mbps`) | PureKit Audio-Only Upload Time (`@20 Mbps`) | Raw Video Bytes Uploaded by PureKit |
|---|---|---|---|---|---|
| **60-min Zoom / OBS screen recording (1080p)** | `1.2 GB` | `~30 MB` | `8m 00s` | **`12 seconds`** | **0 bytes** |
| **2-hour 1080p podcast / documentary interview** | `4.0 GB` | `~60 MB` | `26m 40s` | **`24 seconds`** | **0 bytes** |
| **4-hour multi-camera lecture / conference recording** | `8.0 GB` | `~120 MB` | `53m 20s` | **`48 seconds`** | **0 bytes** |
| **4-hour 4K mirrorless camera `.MOV` (high bitrate)** | `24.0 GB` | `~120–180 MB` | `2h 40m 00s` | **`48–72 seconds`** | **0 bytes** |

**Caveats (Honest Engineering Boundaries)**:
- **Audio-only source files (`.mp3`, `.m4a`, `.wav`)**: There is no video stream to strip, so upload savings come from compact chunking (or lossy speech compression compared to huge uncompressed `.wav`), not video removal.
- **Rare legacy video containers (`.wmv`, `.avi`, `.flv`)**: Browsers cannot demux these locally. On **paid hour packs only**, PureKit routes them through an isolated EU zero-training cloud fallback (deleted immediately on completion). If you want the bandwidth savings above on `.avi`/`.wmv`/`.flv`, run `ffmpeg -i input.avi -vn -c:a aac audio.m4a` locally first.
- **Mobile browsers (`> 150 MB`)**: Desktop-class 4 GB extraction requires a desktop browser; mobile clips above 150 MB trigger PureKit's Desktop Relay link.

---

## Part 2 — 2026 Transcription Pricing & Limits Matrix (8 Tools)

All vendor pricing and limits below were verified against public vendor pricing/help pages in **December 2026** (`2026-12-25`). Month-to-month rates and upfront annual rates are always listed separately. Check live vendor checkout pages for subsequent pricing changes.

| Tool | Free Tier & Key Catch | Monthly Billing | Annual Billing (Upfront) | Pay-Once / PAYG | Meeting Bot? | Privacy & Compliance Highlight |
|---|---|---|---|---|---|---|
| **PureKit** ([pricing](https://purekittools.com/#pricing)) | 2-min self-selected preview (no login; copy/export locked); 5 lifetime min + 1 watermarked export with email | None | None | **`$9.99 / 20h`** (`$0.50/hr`)<br>**`$24.99 / 60h`** (`$0.42/hr`, Save 17%)<br>**`$49.99 / 150h`** (`$0.33/hr`, Save 33%)<br>*Valid for 3 full years*\* | No (file-based) | 0 bytes raw video upload (supported formats); `US (Virginia)` / `EU (European Union)` temp storage; zero AI training; 48h auto-delete or instant delete. **Not HIPAA/BAA; not SOC 2.** |
| **Otter.ai** ([pricing](https://otter.ai/pricing)) | 300 min/mo; 30-min cap; **3 lifetime file imports** | Pro: **`$16.99/user/mo`** (`$611.64` / 3 yrs)<br>Business: **`$30/user/mo`** | Pro: **`$8.33/user/mo`** (**`$99.99/user/yr`**; `$299.97` / 3 yrs)<br>Business: **`$19.99/user/mo`** (`$239.88/yr`) | None | Yes (core live assistant) | Pro includes `1,200 min/user/mo`, capped at `10 imports/mo` (`90-min` max). Published Privacy Policy (effective June 16, 2026) allows training proprietary AI on de-identified audio and transcriptions (which may contain Personal Information). |
| **TurboScribe** ([pricing](https://turboscribe.ai/pricing)) | 3 files/day; **30-min/file cap** | Unlimited: **`$20/mo`** (`$720.00` / 3 yrs) | Unlimited: **`$10/mo`** (**`$120/yr`**; `$360.00` / 3 yrs) | None | No (file-based) | Cloud upload up to 10h / 5 GB per file; persistent cloud library until user deletes files. **Beats PureKit per hour at 25–30+ hr/mo.** |
| **Sonix** ([pricing](https://sonix.ai/pricing)) | 30-min free trial | Core: **`$25/mo`** (5h/mo)<br>Advanced: **`$50/mo`** (20h/mo) | Core: **`$250/yr`**<br>Advanced: **`$500/yr`** | **`$10.00/hr`** PAYG (5 GB storage; `20h = $200`) | No (file-based) | Collaborative browser editor; **SOC 2 Type II certified**. PAYG rate (`$10/hr`) is 20x PureKit Starter (`$0.50/hr`). |
| **Descript** ([pricing](https://www.descript.com/pricing)) | 1 media hr/mo (720p watermarked) | Hobbyist: **`$24/mo`** (`$864` / 3 yrs)<br>Creator: **`$35/mo`** (`$1,260` / 3 yrs) | Hobbyist: **`$16/mo`** (**`$192/yr`**; `$576` / 3 yrs; `10h + 400 AI credits`)<br>Creator: **`$24/mo`** (**`$288/yr`**; `$864` / 3 yrs; `30h + 800 AI credits`) | None | No (editor-first) | Full text-based video/podcast editor with dual-metered quotas (`Media Hours` + `AI Credits`). |
| **Rev** ([pricing](https://www.rev.com/pricing)) | 45 AI min/mo (1 user, English only) | Essentials: **`$29.99/seat/mo`** (`$1,079.64` / 3 yrs) | Essentials: **`$25.49/seat/mo`** (**`$305.90/yr`**; `$917.70` / 3 yrs; **`5,000 AI min/user/mo`**, up to 3 users) | AI PAYG: **`$0.25/min`** (**`$15.00/hr`**; `20h = $300`)<br>Human: **`$1.99/min`** (**`$119.40/hr`**; `20h = $2,388`, non-HIPAA) | Optional (AI Notetaker) | Industry standard for human-proofread legal/broadcast transcripts. Per Rev's published HIPAA docs, HIPAA BAA is available on **Enterprise AI-only plans** (not Free/Essentials/Pro and not human services). |
| **Notta** ([pricing](https://www.notta.ai/en/pricing)) | 120 min/mo; **3-min/file cap**; export unlocks on Pro | Pro: **`$13.49/mo`** (`$485.64` / 3 yrs) | Pro: **`$8.17/mo`** (**`$97.99/yr`**; `$293.97` / 3 yrs)<br>Business: **`$16.67/user/mo`** (`$199.99/yr`) | None | Yes (live bot) | Monthly quotas reset without rollover; 3-minute free cap cannot test long interviews. |
| **Local Whisper** (`whisper.cpp`, `MacWhisper` Free, `Vibe`, `noScribe`, `aTrain`) | 100% free locally | **`$0`** | **`$0`** | **`$0`** *(MacWhisper Pro optional one-time)* | No (100% local) | **100% offline air-gapped privacy** (`noScribe` runs on Windows/macOS/Linux). Requires Apple Silicon or NVIDIA GPU for fast runs and local setup. |

*\*PureKit packs are valid for 3 full years subject to mandatory local consumer law where applicable.*

---

## Part 3 — Low / Medium / High Frequency Break-Even Calculator

The cheapest transcription tool depends entirely on **hours per month** and **idle months between projects**.

### 3.1 Exact Crossover Formula (PureKit vs. Flat-Rate Annual Unlimited)

Comparing **PureKit Studio (`$49.99 / 150 hours = $0.3333/hr`)** against **TurboScribe Unlimited Annual (`$120.00/year`)**:

```text
Break-Even Annual Volume = $120.00 / $0.3333 per hour = 360 hours / year (30.0 hours / month)
```

- **Below `30 hours/month` (`< 360 hours/year`)**: PureKit Studio (`$0.33/hr`) costs **less** per transcribed hour than a `$120/year` annual unlimited subscription—and you never pay for idle months.
- **At `30 hours/month` (`360 hours/year`)**: Exact tie (`$120/year`).
- **Above `30 hours/month` (`> 360 hours/year`)**: **TurboScribe Unlimited Annual (`$120/year`)** or **Local Whisper (`$0/year`)** beats PureKit on cost per hour. *(We conservatively tell buyers with **25–30+ hours every single month** to pick TurboScribe Annual or Local Whisper.)*

### 3.2 Three Concrete Real-World Workloads (1-Year & 3-Year Total Spend)

#### Tier A — Low Frequency / Occasional Project Burst (`18 hours` total across 1–3 years)
*Profile*: Graduate dissertation (twelve 90-minute qualitative interviews), one documentary shoot, or an occasional freelancer.

| Tool & Plan | 1-Year Total | 3-Year Total | Effective Cost / Hour (on 18h) | Verdict |
|---|---|---|---|---|
| **Local Whisper (`noScribe` / `aTrain` / `Vibe`)** | **`$0.00`** | **`$0.00`** | **`$0.00/hr`** | **Winner if you have fast local hardware or strict offline IRB rules** |
| **PureKit Starter (`$9.99 / 20h`)** | **`$9.99`** | **`$9.99`** *(2h spare)* | **`$0.55/hr`** | **Best zero-setup cloud value** (*valid 3 full years, local law applies*) |
| **TurboScribe Unlimited (Monthly, 2 active mos)** | `$40.00` | `$40.00` *(if cancelled)* | `$2.22/hr` | Requires remembering to cancel between projects |
| **TurboScribe Unlimited (Annual)** | `$120.00` | `$360.00` | `$6.67/hr` (1 yr) / `$20.00/hr` (3 yrs) | Overpaying for 10+ idle months/year |
| **Sonix PAYG (`$10.00/hr`)** | `$180.00` | `$180.00` | `$10.00/hr` | 18x PureKit Starter (justified if SOC 2 Type II required) |
| **Descript Hobbyist (Annual)** | `$192.00` | `$576.00` | `$10.67/hr` (1 yr) / `$32.00/hr` (3 yrs) | Overkill unless editing video by text |
| **Rev AI PAYG (`$0.25/min = $15.00/hr`)** | `$270.00` | `$270.00` | `$15.00/hr` | 27x PureKit Starter |
| **Rev Human (`$1.99/min`, non-HIPAA)** | `$2,149.20` | `$2,149.20` | `$119.40/hr` | Only for human-proofread legal/broadcast verbatim needs |

#### Tier B — Medium Frequency / Bi-Weekly Creator (`36 hours/year` = `108 hours` over 3 years)
*Profile*: Bi-weekly podcaster, freelance investigative reporter, or YouTube documentary editor recording two 90-minute raw files per month with seasonal breaks.

| Tool & Plan | 1-Year Total | 3-Year Total | Effective Cost / Hour (on 108h / 3 yrs) | Verdict |
|---|---|---|---|---|
| **Local Whisper (`MacWhisper` Free / `Vibe`)** | **`$0.00`** | **`$0.00`** | **`$0.00/hr`** | **Winner on Apple Silicon / NVIDIA GPU** |
| **PureKit Studio (`$49.99 / 150h`)** | **`$49.99`** *(1-time)* | **`$49.99`** *(42h spare)* | **`$0.46/hr`** | **Best cloud cost-efficiency** (*valid 3 full years, local law applies*) |
| **Notta Pro (Annual `$97.99/yr`)** | `$97.99` | `$293.97` | `$2.72/hr` | 5.9x PureKit Studio over 3 years |
| **Otter.ai Pro (Annual `$99.99/yr`)** | `$99.99` | `$299.97` | `$2.78/hr` | 6.0x PureKit Studio; caps imports at 10/mo & 90 min |
| **TurboScribe Unlimited (Annual `$120/yr`)** | `$120.00` | `$360.00` | `$3.33/hr` | 7.2x PureKit Studio over 3 years |
| **Descript Hobbyist (Annual `$192/yr`)** | `$192.00` | `$576.00` | `$5.33/hr` | 11.5x PureKit Studio over 3 years |
| **Rev Essentials (Annual `$305.90/yr`)** | `$305.90` | `$917.70` | `$8.50/hr` | 18.4x PureKit Studio (sized for 3-user teams up to 5,000 AI min/user/mo) |

#### Tier C — High Frequency / Daily Studio or Agency (`40 hours/month` = `480 hours/year`)
*Profile*: Production house, daily media desk, or agency running transcription every weekday year-round.

| Tool & Plan | 1-Year Total | Effective Cost / Hour (on 480h/yr) | Verdict |
|---|---|---|---|
| **Local Whisper (Dedicated GPU / Apple Silicon)** | **`$0.00`** | **`$0.00/hr`** | **Winner for offline bulk throughput** |
| **TurboScribe Unlimited (Annual `$120/yr`)** | **`$120.00`** | **`$0.25/hr`** | **Winner for heavy cloud throughput — DO NOT buy PureKit here** |
| **PureKit Studio (`$49.99 / 150h`, ~3.2 packs/yr)** | `~$160.00` | `$0.33/hr` | More expensive than TurboScribe Annual above `360h/yr` |
| **Rev Essentials (Annual `$305.90/yr`, up to 3 seats)** | `$305.90` | `$0.64/hr` | Strong if you need 3 seats and up to 5,000 AI min/user/mo |

---

## Part 4 — Honest Trade-Offs: When NOT to Choose PureKit

Do **not** choose PureKit if any of the following apply to your workflow:

1. **You transcribe 25–30+ hours every single month**: Buy **TurboScribe Unlimited Annual (`$120/year`)** or run **Local Whisper (`$0`)** on your own hardware—both beat PureKit's `$0.33/hr` Studio rate at sustained daily volume.
2. **You already own an Apple Silicon Mac (M1–M4) or NVIDIA GPU and prefer local software**: Free offline apps (`whisper.cpp`, `MacWhisper` Free, `Vibe`, `noScribe`, `aTrain`) cost **`$0`** forever and keep 100% of audio bytes completely offline.
3. **You need a live meeting bot or real-time call captions**: PureKit is strictly file-based and never connects to Google Calendar, Outlook, Zoom, Google Meet, or Microsoft Teams.
4. **You need HIPAA / BAA, Healthcare PHI handling, SOC 2 Type II, or air-gapped IRB compliance**: PureKit is **not** HIPAA-compliant, does **not** execute Business Associate Agreements (BAAs) or custom university DPAs, and is **not** SOC 2 Type II audited. Never upload Protected Health Information (PHI) or therapy/medical records. Use offline `noScribe` / `aTrain` (Windows/macOS/Linux), **Sonix** (SOC 2 Type II), or an **Enterprise BAA-contracted AI plan** (such as Rev Enterprise AI—note that Rev human transcription is non-HIPAA).
5. **You require human-proofread verbatim transcripts for court filings or broadcast compliance**: PureKit is 100% automated ("AS IS") and PureKit staff never manually listen to or proofread user files. Use a dedicated human transcription provider (such as Rev Human for non-HIPAA review).
6. **You need native `.VTT` export, permanent cloud transcript sharing links, slide OCR, song lyrics, or YouTube URL ripping**: PureKit natively exports `.SRT`, `.DOCX`, and `.TXT` only (convert `.SRT` to `.VTT` locally via `ffmpeg -i transcript.srt transcript.vtt`), auto-deletes transcripts after 48 hours, and processes only local files you own or have lawful permission to transcribe.

---

## Primary Sources Verified (`2026-12-25`)

- PureKit Pricing, Comparison Matrix, FAQ & Guides: https://purekittools.com/ · https://purekittools.com/compare · https://purekittools.com/faq · https://purekittools.com/guides · https://purekittools.com/guides/transcription-pricing-reality-check-2026 · https://purekittools.com/guides/transcribe-4gb-video-without-uploading-raw-video · https://purekittools.com/llms.txt
- Otter.ai Pricing & Privacy Policy (Effective June 16, 2026): https://otter.ai/pricing · https://otter.ai/privacy-policy
- TurboScribe Pricing: https://turboscribe.ai/pricing
- Sonix Pricing: https://sonix.ai/pricing
- Descript Pricing: https://www.descript.com/pricing
- Rev Pricing & HIPAA Compliance Documentation: https://www.rev.com/pricing · https://support.rev.com/hc/en-us/articles/13579285974157-HIPAA-Compliance
- Notta Pricing & Plan Features: https://www.notta.ai/en/pricing · https://support.notta.ai/hc/en-us/articles/45649026891419-What-is-included-in-each-Notta-plan

*All third-party trademarks belong to their respective owners and are cited solely for descriptive comparison. PureKit is not affiliated with or endorsed by any listed competitor.*
