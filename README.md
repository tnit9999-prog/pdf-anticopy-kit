# PDF Anti-Copy Signer & Exam Leak Tracer — Integration Kit

Official integration templates, OpenAPI schema, n8n workflow, and MCP configuration for **[PDF Anti-Copy Watermark & Digital Signer](https://apify.com/shincr/pdf-anticopy-signer)** (`$0.03`/PDF, free verification).

## What It Does
- **Tamper-Evident PKCS#7 Digital Signature (ISO 32000-1)**: Detects even a single modified digit, swapped contract page, or forged will. Supports Bring Your Own Certificate (BYOC / AATL).
- **2-Layer Invisible Forensic Watermark**:
  1. Invisible text tag (`AP-WM:...`) in safe margin + `/Keywords` metadata.
  2. **64-bit 8×8 Micro-Dot Grid** with 4 corner fiducials — survives screenshots, phone photos, and paper printouts.
- **Free Verification (`mode: "verify"`)**:
  - Digital PDF → cryptographic OpenSSL CMS leaf-certificate verification + per-page watermark consistency check.
  - **Leaked Screenshot / Phone Photo (PNG/JPEG) or Scanned PDF** → built-in 64-bit Micro-Dot Image Decoder recovers the exact `watermark_id` to trace leaks back to the exact seat or recipient.
- **Optional Invisible AI Canary (`ai_canary_text`)**: Embeds an invisible academic-integrity notice or canary phrase in the top safe margin of Text PDFs.

## Teacher ↔ Student Playbook (Exams, Homework, Reports & Course Handouts)
1. **Exams (`SET-A` / `SEAT-01..40`)**: Lock 1 individualized PDF per seat (`dot_opacity: 0.06–0.08` for print/iPad + optional `ai_canary_text`). Keep `tracking-ledger.csv` locally (PDPA/FERPA safe). If a photo leaks to ChatGPT or a group chat, upload the PNG/JPEG to `mode: "verify"` (FREE) to recover the exact `watermark_id` and seat.
2. **Homework & Worksheets (GoodNotes / iPad / Print)**: Even when students write answers with Apple Pencil or pen and re-export, the 64-bit micro-dot identifies if a student copied a classmate's file and renamed it.
3. **Reports, Theses & Certificates**: PKCS#7 digital signature locks every byte against post-submission grade or content tampering (`signature_valid: true` + `trusted_signer: true`).
4. **Paid Course Handouts / E-Books**: Issue 1 copy per buyer with zero visible watermarks and trace pirated screenshots or resold PDFs.

## Files Included
- [`n8n-workflow-template.json`](./n8n-workflow-template.json) — 1-click importable n8n workflow to auto-lock PDFs and verify leaks.
- [`openapi.yaml`](./openapi.yaml) — OpenAPI 3.1 schema for RapidAPI, ChatGPT Custom GPT Actions, and Make.com.
- [`mcp-config.json`](./mcp-config.json) — Plug-and-play MCP config for Claude Desktop, Cursor, Windsurf, and AI Agents via Apify MCP.

## Links
- **Live Actor & API**: https://apify.com/shincr/pdf-anticopy-signer
- **Education Exam-Seal Guide**: https://joborderplus.date/exam-seal
- **Thai DOT Tour Guide Job Order PDF**: https://apify.com/shincr/thai-dot-job-order-pdf
