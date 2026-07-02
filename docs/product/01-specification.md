# CareerTwin — Product Specification (v1)

Owner: Product | Status: Draft for review | Repo: getdipakkumar2008-coder/Resumeparserservice

## 1. Summary
A privacy-first, browser-local web app to import/parse a resume, edit it with a
real-time ATS-safe preview, optionally score it against a job description, and export
clean PDF/DOCX — with no sign-up and no server-side storage of personal data.

## 2. Goals & Success Metrics
| Goal | Metric | Target (v1) |
|---|---|---|
| Fast onboarding via import | Median time from upload to editable profile | < 10 s |
| Parse quality | Field-level parse accuracy on test corpus | >= 90% for contact/experience/education |
| ATS safety | Rendered PDF re-parses back to same key fields | >= 95% field round-trip |
| Privacy | Personal data bytes sent to server | 0 |
| Value | % sessions that export a resume | >= 40% |

## 3. Personas
- **Active applicant (primary):** applying to many roles, wants tailoring + speed.
- **Career switcher:** needs skills-first layout and gap guidance.
- **Privacy-conscious professional:** refuses to upload resume to cloud tools.

## 4. Core User Journeys
1. **Import -> Edit -> Export:** Upload PDF/DOCX -> parsed profile -> tweak -> export.
2. **Build from scratch -> Export:** Empty template -> fill form -> export.
3. **Tailor to a job:** Paste job description -> see fit score + suggestions -> apply edits -> export.

## 5. Feature Specifications

### 5.1 Real-Time Editor & Preview (Must)
- Two-pane UI: structured form (left) + live rendered resume (right).
- Preview reflects edits within 300 ms; toggle PDF/DOCX-style preview.
- Enforced ATS formatting: single column, safe fonts (Arial/Calibri/Times), 10-12pt,
  consistent margins, bullet normalization, MM/YYYY dates.

### 5.2 Import & Parse (Must) — "the parser"
- Accept `.pdf` and `.docx` (max 10 MB).
- Extract: contact block, summary, work experience (company, title, location, dates,
  bullets), education, skills, projects, certifications, links.
- Show a **parse confidence** indicator per section; flag low-confidence fields for review.
- 100% client-side parsing (no upload).

### 5.3 ATS-Safe Templates (Must)
- 2-3 templates, all single-column and Greenhouse/Lever-friendly.
- No tables, icons, images, or multi-column layouts in exported output.

### 5.4 Export (Must)
- Export **PDF** and **DOCX**; selectable text (not rasterized).
- Deterministic output (same input -> same file).

### 5.5 Job-Fit Analysis (Must for MVP+)
- Paste a job description (text).
- Output: overall fit score (0-100), matched vs missing keywords/skills, and
  section-level suggestions (e.g., "add 'LLM'/'prompt engineering' to Skills").
- Suggestions are advisory; user decides what to apply. Runs locally.

### 5.6 ATS Parseability Self-Check (Should)
- Re-parse the generated PDF and show which fields survived, proving ATS-readiness.

### 5.7 Privacy & Local-First (Must — constraint)
- No account, no tracking of personal data; optional local autosave (IndexedDB) with
  a one-click "clear all data." App must function offline after first load.

## 6. Out of Scope (v1)
Job aggregation/scraping, auto-apply, recruiter marketplace, collaboration/sharing,
cover letters, non-US formats, payments, native mobile apps, server-side resume storage.

## 7. Assumptions & Open Questions
- **A1:** Client-only parsing can hit >= 90% accuracy for common resume layouts.
- **A2:** Job-fit uses keyword/skills matching in v1 (no external AI calls) to preserve privacy.
- **Q1:** Do we allow an *optional* cloud AI mode later (explicit opt-in)? -> Owner decision.
- **Q2:** Which 2-3 templates ship first? -> Design to propose.

## 8. Release Plan
- **MVP:** 5.1-5.4 + 5.7 (import, edit, ATS templates, export, local-only).
- **MVP+:** add 5.5 job-fit.
- **Phase 2:** 5.6 self-check, multi-version resumes, role presets, headline variants.
