# Hands-On Verification Guide: Audit 0-Byte Raw Video Upload & Zero Ad Tracking in DevTools

- **Target Application**: https://purekittools.com/
- **Verification Time**: ~2 minutes (no account or payment required)
- **Tested Browsers**: Desktop Chrome, Edge, Firefox, and Safari
- **Last Verified**: `2026-12-25`

Any web tool can claim "local browser extraction" or "privacy-first." Because PureKit runs inside your browser, **you do not have to trust our word—you can inspect every single byte leaving your machine and every cookie written to your browser storage using built-in Developer Tools.**

This guide walks you step-by-step through two reproducible audits:
1. **Audit 1**: Drop a multi-gigabyte `.MP4` or `.MOV` (e.g., 4 GB) and verify in the `Network` panel that **0 bytes of raw video are uploaded**.
2. **Audit 2**: Inspect the `Application` / `Storage` panel and `Network` panel to verify **0 third-party advertising or cross-site tracking cookies**—and inspect the exact minimal first-party storage PureKit actually uses.

---

## Prerequisites

- A desktop computer running **Chrome**, **Edge**, **Firefox**, or **Safari**. *(Mobile browsers restrict per-tab RAM and trigger Desktop Relay above `150 MB`.)*
- Any supported video file you own—ideally a large **`.mp4`**, **`.mov`**, **`.m4v`**, **`.3gp`**, **`.mkv`**, or **`.webm`** recording (for example, a 1 GB–4 GB+ camera `.MOV`, Zoom recording, or OBS capture).
  - *Note*: Do **not** test with legacy `.wmv`, `.avi`, or `.flv` files for Audit 1—modern browsers cannot demux those locally, so PureKit blocks them on free previews and routes them to an isolated EU zero-training cloud fallback on paid hour packs only.
- **No sign-up and no credit card needed**: PureKit's anonymous free preview transcribes any self-selected 2-minute offset *(1 anonymous preview per 24 hours; copy/export locked)* using the exact same browser-local extraction pipeline as paid hour packs.

---

## Audit 1 — Verify 0 Bytes of Raw Video Uploaded (4 GB MP4/MOV Test)

### Step 1: Open DevTools & Lock the Network Capture

1. Open a fresh tab (or Incognito/Private window for a clean baseline) and navigate to **`https://purekittools.com/`**.
2. Open Developer Tools **before** dropping your file:
   - **Chrome / Edge**: Press `F12` (Windows/Linux) or `Cmd + Option + I` (macOS) → click the **Network** tab.
   - **Firefox**: Press `F12` or `Cmd + Option + I` → click the **Network** tab.
   - **Safari**: Enable *Develop* menu (`Safari → Settings → Advanced → Show features for web developers`), press `Cmd + Option + I` → click the **Network** tab.
3. Configure three panel settings so nothing is hidden or cleared:
   - Check **`Preserve log`** (Chrome/Edge/Safari) or **`Persist Logs`** (Firefox).
   - Select the **`Fetch/XHR`** filter (or leave on **`All`** to inspect every single request including static assets).
   - Click the **Clear** icon (`⊘`) right before dropping your file so the capture starts at `0 B transferred`.

### Step 2: Select Region, Drop Your 4 GB Video & Start the 2-Minute Free Preview

1. On `purekittools.com`, choose your temporary storage region: **`US (Virginia)`** or **`EU (European Union)`**.
2. Drop your large `.MP4`, `.MOV`, `.M4V`, `.3GP`, `.MKV`, or `.WebM` file onto the dropzone (`Drop audio or video here`).
3. Watch the local extraction indicator (`Local browser extraction: 0 bytes raw video uploaded`) complete in your browser.
   - *Tip*: Optionally open your OS Task Manager / Activity Monitor while extraction runs—on `.MP4`/`.MOV` files, PureKit's pure-JS `File.slice()` sparse reader reads only ISO BMFF box headers (`moov`/`co64`) and audio byte ranges rather than loading all 4 GB into browser RAM.
4. *(Optional)* Expand **`Preview start`** and drag the slider to any timestamp (e.g., `01:15:00` inside a 2-hour 4 GB recording) to confirm random-offset local audio slicing.
5. Click to run the free 2-minute preview.

### Step 3: Inspect the Network Waterfall — Pass vs. Fail Checklist

Look at every outbound request to `purekittools.com` in the **Network** panel.

#### What You SHOULD See (PASS)

| Request Pattern | Expected Method & Size | What It Means |
|---|---|---|
| `POST /api/v1/jobs` | Tiny JSON metadata (~`0.5–2 KB`) | Registers the job, selected region (`US` or `EU`), and segment count. Contains zero raw video bytes. |
| `POST /api/v1/jobs/<jobId>/segments/<idx>/upload` | **Small extracted audio chunk only** (typically `~1–3 MB` for a 2-minute preview; **`~5–8 MB` per 5-minute segment** on full paid jobs) | Only the browser-extracted audio slice is uploaded—never the multi-gigabyte video container. Check the **Request Headers → `Content-Length`** and **`Content-Type`**. |
| `POST /api/v1/jobs/<jobId>/segments/<idx>/transcribe` | Tiny JSON trigger (`< 1 KB`) | Triggers zero-training speech-to-text inference on the uploaded audio segment. |
| `GET /api/v1/jobs/<jobId>` | Small JSON status responses | Polls transcription progress and fetches the finished transcript text/timestamps. |
| **Total outbound request bytes** | **A few megabytes total** (e.g., `< 5 MB` for a 2-minute preview of a 4 GB video; `~60–120 MB` total across all segments for a 2–4 hour full paid video) | Confirms **95%–99%+** of the 4 GB video file never left your disk. |

#### What You MUST NOT See on Supported Formats (FAIL Conditions)

- **ZERO** requests to `/api/v1/jobs/cloud-fallback/init` or `/api/v1/jobs/<jobId>/cloud-fallback/confirm` *(that endpoint is strictly reserved for paid-pack legacy `.wmv`/`.avi`/`.flv` files)*.
- **ZERO** multi-hundred-megabyte or multi-gigabyte `PUT`/`POST` uploads (no `4,000,000,000`-byte `Content-Length` to any origin or R2 presigned URL).
- **ZERO** outbound video transfers to any third-party domain.

### Step 4: Bonus — Verify Instant Server Deletion (`DELETE`)

Once your preview (or paid transcript) appears:
1. Keep the **Network** tab open.
2. Click **`Delete from servers now`** inside the transcript view.
3. Confirm you see **`DELETE /api/v1/jobs/<jobId>`** returning HTTP `200`, immediately removing the temporary audio chunk(s) and transcript from the selected regional R2 bucket and job view.

---

## Audit 2 — Verify Zero Advertising & Third-Party Tracking Cookies

PureKit does not load Google Analytics (`_ga`), Meta Pixel (`_fbp`), LinkedIn Insight, TikTok Pixel, or any ad-retargeting SDK. Here is how to verify that in 30 seconds.

### Step 1: Check Cookies in DevTools

1. Open DevTools on `https://purekittools.com/`:
   - **Chrome / Edge**: **Application** tab → **Storage → Cookies → `https://purekittools.com`**
   - **Firefox**: **Storage** tab → **Cookies → `https://purekittools.com`**
   - **Safari**: **Storage** tab → **Cookies**
2. Check every cookie present and compare against PureKit's complete disclosed list:

| Storage Type | Key Name | Purpose (Strictly Necessary First-Party Only) | Ad / Cross-Site Tracking? |
|---|---|---|---|
| **Cookie** | `pk_anon` | Anonymous free-preview rate-limiting (1 anonymous preview per 24h) | **No** |
| **Cookie** | `pk_session` | Authenticated sign-in session (HttpOnly; only set after 1-click email login) | **No** |
| **Local Storage** | `purekit_device_fp` | First-party trial anti-abuse token | **No** |
| **Local Storage** | `purekit_last_job_id` | Recovers your active job view if you refresh the tab | **No** |
| **Session Storage** | `pk_pending_signup_source` | Tab-scoped signup funnel deduplication (cleared when tab closes) | **No** |
| **Session Storage** | `pk_utm_attribution` | Tab-scoped attribution deduplication (cleared when tab closes) | **No** |

**What you MUST NOT see**: No `_ga`, `_gid`, `_gat`, `_fbp`, `_fbc`, `_ttp`, `IDE`, `fr`, `ajs_anonymous_id`, or any third-party domain cookies.

### Step 2: Verify Cookie-Free EU Analytics & Legal-Page Silence

PureKit uses **Umami Cloud (EU)** for anonymous, cookie-free aggregate product analytics on product landing pages (`/`, `/alternatives/*`, and `/use-cases/*`).

1. On `https://purekittools.com/`, inspect the **Network** panel: if analytics is active, any Umami beacon sets **0 cookies**, stores **0 `localStorage` tracking IDs**, transmits **0 PII** (no email, no filenames, no order IDs), and honors the browser's **Do Not Track (`DNT: 1`)** header.
2. Now open any legal or compliance page—**`/privacy`**, **`/terms`**, **`/refund-policy`**, **`/withdraw`**, **`/dmca`**, or **`/about`**—with **Network** open and **Clear** clicked first:
   - **Expected Result (PASS)**: **Zero Umami script loads and zero analytics beacons** fire on any legal/compliance page.

---

## Reproducible Local Verification Without Uploading Anything (Optional CLI Sanity Check)

If you want to verify how small the audio track inside your own 4 GB video actually is before even opening a browser, run `ffprobe` locally:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,bit_rate,duration \
  -of default=noprint_wrappers=1 your-4gb-video.mp4
```

Compare the audio stream's `bit_rate × duration / 8` against the total file size on disk—you will see why skipping raw video pixels eliminates **95%–98.5%+** of network transfer on almost every modern camera, Zoom, or screen recording.

---

## Found a Discrepancy?

If you ever observe unexpected network traffic, an undocumented cookie, or a browser extraction regression on a supported container (`.mp4`, `.mov`, `.m4v`, `.3gp`, `.mkv`, `.webm`, `.fmp4`):
- Email **`support@purekittools.com`** with your browser version, OS, container extension, approximate file size, and the request URL path from DevTools (**never attach private audio/video files or session cookies**).
- You can also inspect the complete data retention and sub-processor specification in [`PRIVACY-AND-DATA-LIFECYCLE.md`](./PRIVACY-AND-DATA-LIFECYCLE.md).
