# PureKit Privacy & Data Lifecycle Specification

- **Target Audience**: Freelance journalists, academic & qualitative researchers, documentary & podcast editors
- **Canonical Privacy Policy**: https://purekittools.com/privacy
- **Canonical Terms & Acceptable Use**: https://purekittools.com/terms
- **Policy Baseline**: `Policy 2026-12-v1`
- **Last Verified**: `2026-12-25`
- **Operator**: PureKit Studio (Independent Developer), Beijing, China
- **Merchant of Record (MoR)**: Creem — Armitage Labs OÜ, Rotermanni 14, Tallinn 10111, Estonia (`https://www.creem.io/`)
- **Privacy & Support Inbox**: `support@purekittools.com` *(response target: 24–48 hours; never attach private audio/video files)*

> **Important Compliance Notice Up Front**: PureKit is **NOT HIPAA-compliant**, does **NOT** execute Business Associate Agreements (BAAs) or custom university Data Processing Agreements (DPAs), and is **NOT SOC 2 Type II audited**. Do **not** upload Protected Health Information (PHI), clinical therapy sessions, or recordings governed by an air-gapped Institutional Review Board (IRB) protocol. See [Section 6: Hard Boundaries & Safer Alternatives](#6-hard-boundaries--when-to-use-offline-or-baa-tools-instead).

---

## 1. End-to-End Media & Transcript Lifecycle (Step by Step)

```text
[1] Local Disk (Your Computer)
      │  • Supported formats (MP4/MOV/M4V/3GP/MKV/WebM/fMP4/M4A/MP3/WAV/OGG/FLAC)
      │  • Browser-local audio extraction (File.slice() sparse reader / Web Worker)
      │  • 0 bytes of raw video pixels leave your device
      ▼
[2] Encrypted TLS Transit (5-min / 5–8 MB audio segments, 4-sec overlap)
      │  • Sent to your chosen temporary storage region:
      │      - US (Virginia)  [Cloudflare R2]
      │      - EU (European Union)  [Cloudflare R2]
      ▼
[3] Ephemeral Zero-Training Speech-to-Text Inference
      │  • Encrypted TLS inference on zero-training configurations
      │  • Single-file anonymous speaker labels (Speaker 1, Speaker 2) — ZERO voiceprints
      │  • Routine operations involve zero manual human access: PureKit staff never listen to, review, or manually transcribe audio
      ▼
[4] Transcript Export (Paid Packs: .SRT / .DOCX / .TXT)
      │  • Download directly to your local machine
      ▼
[5] Permanent Two-Layer Deletion
      │  • Layer 1 (Instant): Click "Delete from servers now" → DELETE /api/v1/jobs/:id
      │  • Layer 2 (Automatic): Hard auto-purge at 48 hours maximum
      │  • Zero media bytes, direct audio links, or transcript text written to error logs
```

---

## 2. Regional Temporary Storage (`US (Virginia)` vs. `EU (European Union)`)

Before dropping a file on `https://purekittools.com/`, you select which regional Cloudflare R2 bucket temporarily stores your extracted audio chunks and generated transcript during the 48-hour lifecycle window:

| Region Option | Temporary Object Storage Location | Pricing & Speed | Zero-Training & 48h Purge |
|---|---|---|---|
| **`US (Virginia)`** | Cloudflare R2 regional storage in Virginia, United States | Identical | Identical (48h auto-delete or instant manual delete) |
| **`EU (European Union)`** | Cloudflare R2 regional storage in the European Union | Identical | Identical (48h auto-delete or instant manual delete) |

### Legacy Format Exception (`WMV`, `AVI`, `FLV` — Paid Packs Only)
Modern browsers cannot demux legacy `.wmv`, `.avi`, or `.flv` containers locally. When a paid hour-pack user drops one of those legacy formats:
- PureKit routes the file over encrypted TLS to its **isolated EU zero-training cloud fallback** (**`api.eu.assemblyai.com`** by default), where audio is exempt from AI model training by default.
- Immediately upon transcription completion, PureKit issues `DELETE /v2/transcript/{id}` to remove the remote transcript and immediately deletes the temporary raw R2 object.
- **Free previews do not use cloud fallback.** If you require strict 0-byte raw video upload on a legacy file, convert it locally to `.m4a`, `.mp3`, `.wav`, or standard `.mp4` first.
- **Filename hygiene tip**: Avoid placing personal names or sensitive identifiers in legacy `.wmv`/`.avi`/`.flv` filenames before upload.

### Cross-Border Transfer Disclosure
PureKit is operated by **PureKit Studio (Independent Developer), Beijing, China**, using six named sub-processors (listed in Section 4) under encrypted TLS and Standard Contractual Clauses (SCCs) or equivalent lawful transfer safeguards where applicable. Routine service operations do **not** involve manual human inspection of your audio files or transcript text.

---

## 3. Two-Layer Media Deletion vs. Separate Non-Audio Billing Records

For legal and accounting transparency, PureKit strictly separates **ephemeral media/transcript data** from **non-audio billing and anti-fraud records**:

| Data Category | What It Contains | Retention Period | How to Delete Early |
|---|---|---|---|
| **Temporary Audio Chunks & Generated Transcripts** | Extracted audio segments (`.m4a`/audio slices) and `.SRT`/`.DOCX`/`.TXT` transcript content | **48 hours maximum** (automatic hard purge) | Click **`Delete from servers now`** in the transcript view for immediate permanent deletion (`DELETE /api/v1/jobs/:id`). Irreversible—download exports first. |
| **Application Error Logs** | Technical error codes, HTTP status, timestamps | Rotating operational window | Contains **0 raw media bytes**, **0 direct audio URLs**, and **0 plaintext transcript content**. |
| **Billing, Ledger & Anti-Chargeback Audit Metadata** | Purchase email, Creem Order ID, prepaid hour-pack balance ledger, checkout immediate-access consent timestamp, export/withdrawal audit events (**zero audio, zero transcript text**) | **15–18 months (`548 days`, auto-pruned after 548 days)** for tax, anti-chargeback, and consumer-law compliance. Active hour-pack ledgers are retained as needed to honor the **3-year validity window** *(subject to mandatory local consumer law where applicable)*. | Authenticated `POST /api/v1/privacy/delete` with `{ "confirm": "DELETE_MY_DATA" }` revokes sessions, purges active media/transcripts, and pseudonymizes email records (subject only to open bank disputes or active jobs). |

---

## 4. Zero AI Model Training & Complete Named Sub-Processor List

PureKit **never** uses customer audio recordings or generated transcripts to train, fine-tune, or evaluate AI models, and **never** sells or shares personal information for advertising.

All six sub-processors disclosed in PureKit's [Privacy Policy](https://purekittools.com/privacy):

| Sub-Processor | Jurisdiction / Region | Strict Operational Role | Receives Audio / Transcripts? |
|---|---|---|---|
| **Creem (`Armitage Labs OÜ`)** | Tallinn, Estonia (EU) | Merchant of Record: checkout, payment processing, fraud prevention, global VAT/sales tax, itemized invoices (`CREEM.IO*PureKit`). PureKit servers never touch card numbers or CVV codes. | **No** |
| **Cloudflare** (`Workers`, `D1`, `R2`, `Workers AI`, `Turnstile`) | Global Edge + selected `US (Virginia)` or `EU (European Union)` R2 | Edge hosting, D1 non-audio ledger, 48-hour regional R2 temporary storage, primary zero-training speech-to-text inference, and Turnstile anti-bot checks. | **Temporary encrypted audio & transcript (<=48h, zero-training)** |
| **DeepInfra** | Cloud inference API (encrypted TLS) | Standby zero-training speech-to-text inference when primary capacity is unavailable. | **Transient inference only (zero-training)** |
| **AssemblyAI** | **EU endpoint (`api.eu.assemblyai.com`) by default** | Isolated cloud fallback strictly on paid hour packs for rare legacy containers (`WMV`, `AVI`, `FLV`). Exempt from AI training by default; remote transcript (`DELETE /v2/transcript/{id}`) and temporary R2 file deleted immediately upon completion. | **Legacy WMV/AVI/FLV paid jobs only (immediate deletion)** |
| **Resend** | Transactional email API | Delivers 1-click sign-in links (15-min single-use), durable-medium receipts, Desktop Relay links, 6-digit `/withdraw` verification codes, and low-balance notices (at most 1 plain-text email/30 days when `< 60 min` remain; zero tracking pixels). | **No** |
| **Umami Cloud (EU)** | European Union | Cookie-free, anonymous aggregate product analytics. Zero cookies, zero `localStorage` tracking IDs, zero PII, Do Not Track respected, and **disabled on `/privacy`, `/terms`, `/refund-policy`, `/withdraw`, `/dmca`, and `/about`**. | **No** |

### Single-File Speaker Labels (Zero Biometric Voiceprints)
PureKit labels speaker turns anonymously as `Speaker 1`, `Speaker 2`, etc., strictly within a single file. PureKit does **not** extract biometric voiceprints, does **not** identify speakers across separate recordings, and does **not** process GDPR Article 9 special-category biometric identification data or Illinois BIPA biometric identifiers.

---

## 5. User Rights: Self-Service Deletion, GDPR, CCPA & UK DUAA 2025

1. **Instant Job Deletion (Per Recording)**: Click **Delete from servers now** inside any transcript view to immediately erase temporary audio chunks and transcript text.
2. **Self-Service Account Deletion (API / Signed-In)**: Signed-in users can trigger immediate account deletion via authenticated:
   ```http
   POST /api/v1/privacy/delete
   Content-Type: application/json

   { "confirm": "DELETE_MY_DATA" }
   ```
   This revokes active sessions, purges any remaining temporary audio/transcripts, and pseudonymizes email records (subject only to an active bank dispute or currently running job).
3. **GDPR / CCPA Data Subject Requests (DSARs)**: Email **`support@purekittools.com`** from your account email to request access, export, correction, or deletion. Verified requests are fulfilled within **30 calendar days**.
4. **UK Data Protection Complaints (DUAA 2025 / DPA 2018 s.164A)**: Email **`support@purekittools.com`** with subject line **`Data Protection Complaint`**. PureKit acknowledges receipt in writing within **30 calendar days** and provides a written investigation outcome. UK residents also retain the right to lodge a complaint with the UK Information Commissioner's Office (ICO) at `https://ico.org.uk/make-a-complaint/`.
5. **14-Day Self-Service Electronic Withdrawal (No Login Required)**: Visit **[`https://purekittools.com/withdraw`](https://purekittools.com/withdraw)** within 14 calendar days of purchase with your Creem Order ID and purchase email (`<= 30 min` used = **100% refund**; `> 30 min` used = exact pro-rata refund `(Unused Minutes / Total Pack Minutes) * Amount Paid`; `$0` refund fee; submitted via Creem within 1–2 business days).

---

## 6. Hard Boundaries: When to Use Offline or BAA Tools Instead

Journalists, academic researchers, and editors have diverse threat models. PureKit is built for everyday practical confidentiality—not high-assurance institutional or clinical compliance.

| Threat Model / Requirement | Is PureKit Appropriate? | Recommended Alternative |
|---|---|---|
| **Standard journalism, podcasting, documentary, or non-sensitive academic interviews** *(where you have lawful recording consent and want no meeting bots, 0-byte raw video upload, zero AI training, and 48h auto-deletion)* | **Yes** (verify network behavior first using [`VERIFY-ZERO-VIDEO-UPLOAD.md`](./VERIFY-ZERO-VIDEO-UPLOAD.md)) | Or local offline Whisper if you have an Apple Silicon Mac or NVIDIA GPU |
| **Confidential whistleblower / hostile-state source protection** | **No** — any cloud inference touches external servers over the internet | **100% air-gapped offline local transcription** (`whisper.cpp`, `noScribe`, `aTrain`) on an offline machine |
| **Healthcare, clinical therapy, or Protected Health Information (PHI / HIPAA)** | **No — strictly prohibited.** PureKit is **not HIPAA-compliant** and offers **no BAA**. | Offline air-gapped `noScribe` / `aTrain`, or an **Enterprise BAA-contracted AI transcription plan** (note: verify scope—e.g., Rev HIPAA covers Enterprise AI plans only, not human transcription) |
| **University IRB requiring strict offline local-only storage or a custom signed university DPA** | **No** — PureKit cannot execute custom institutional DPAs or vendor-portal onboarding | **`noScribe`** (open-source qualitative research transcriber for Windows/macOS/Linux) or **`aTrain`** |
| **Enterprise security review requiring SOC 2 Type II certification** | **No** — PureKit is an independent developer utility and is not SOC 2 Type II audited | **Sonix** (SOC 2 Type II certified) or self-hosted Whisper on approved internal infrastructure |
| **Court-certified or human-proofread verbatim transcripts** | **No** — PureKit is 100% automated ("AS IS"); staff never manually listen to or proofread audio | Dedicated human transcription provider (e.g., Rev Human for non-HIPAA legal/broadcast review) |

### Lawful Recording Consent Reminder
Only transcribe recordings you own or have lawful permission to process. Comply with applicable one-party or all-party recording consent laws in your jurisdiction (such as California, Illinois, Florida, Pennsylvania, and Washington in the US, and applicable EU/UK data protection laws) before recording or transcribing any conversation.
