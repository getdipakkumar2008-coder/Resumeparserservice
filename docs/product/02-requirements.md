# CareerTwin — Requirements (v1)

Traceability: FR = Functional Requirement, NFR = Non-Functional, MoSCoW priority.

## Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| FR-1 | Import resume from PDF/DOCX | Must | Given a valid <=10MB .pdf/.docx, when uploaded, then a structured, editable profile is produced client-side with no network upload. |
| FR-2 | Parse into structured sections | Must | Contact, experience, education, skills, projects, certs, links are populated; each section shows a parse-confidence state. |
| FR-3 | Flag low-confidence fields | Should | Fields below confidence threshold are visually marked for user review. |
| FR-4 | Real-time preview | Must | Edits reflect in the rendered resume within 300 ms. |
| FR-5 | Enforce ATS formatting | Must | Output is single-column, uses a safe font at 10-12pt, normalizes bullets, and formats dates as MM/YYYY. |
| FR-6 | Provide 2-3 ATS templates | Must | User can switch templates; none contain tables/columns/images in export. |
| FR-7 | Export PDF | Must | Exported PDF contains selectable text and matches the preview. |
| FR-8 | Export DOCX | Must | Exported DOCX opens in Word/Google Docs with intact structure. |
| FR-9 | Build from scratch | Must | User can create a resume with no import via the form. |
| FR-10 | Job-fit score | Must (MVP+) | Given a pasted job description, a 0-100 fit score and matched/missing keyword lists are shown, computed locally. |
| FR-11 | Fit-based suggestions | Should | Actionable, section-level suggestions are listed; applying one updates the profile. |
| FR-12 | ATS parseability self-check | Should | Re-parsing the exported PDF reports which key fields were recovered. |
| FR-13 | Local autosave | Should | Work persists in-browser (IndexedDB) and restores on reload. |
| FR-14 | Clear all data | Must | One action deletes all locally stored data and resets the app. |

## Non-Functional Requirements

| ID | Category | Requirement | Target |
|---|---|---|---|
| NFR-1 | Privacy | No personal resume data transmitted to any server | 0 bytes of PII off-device |
| NFR-2 | Offline | App works offline after initial load | All core flows function offline |
| NFR-3 | Performance | Import-to-editable time | < 10 s median (typical 2-page resume) |
| NFR-4 | Accuracy | Field-level parse accuracy on test corpus | >= 90% (contact/experience/education) |
| NFR-5 | Fidelity | Preview vs exported output match | Visual + field parity |
| NFR-6 | Compatibility | Browsers | Latest Chrome, Edge, Firefox, Safari |
| NFR-7 | Accessibility | Editor UI | WCAG 2.1 AA |
| NFR-8 | Security | No third-party trackers on pages handling resume data | None present |
| NFR-9 | Reliability | Export success rate | >= 99% for valid inputs |
| NFR-10 | File limits | Max upload size | 10 MB; graceful error above limit |

## Constraints
- **C1:** v1 is US resume standards only.
- **C2:** v1 parsing and job-fit run entirely client-side (no external AI APIs) to honor NFR-1.
- **C3:** No authentication/accounts in v1.

## Test Data & Validation
- Assemble a labeled corpus of ~30-50 diverse resumes (single/two-column originals,
  varied date formats) to measure NFR-4 and FR-2.
- Round-trip test: export -> re-import -> compare fields for FR-12/NFR-5.

## Dependencies & Risks
| Risk | Impact | Mitigation |
|---|---|---|
| Two-column source PDFs parse poorly | Lower accuracy | Detect columns; prompt manual review of flagged fields (FR-3). |
| Client-only AI limits fit-analysis depth | Weaker suggestions | Ship keyword/skills matching v1; consider opt-in cloud mode later (Q1). |
| DOCX/PDF rendering fidelity gaps | Export mismatch | Lock templates; add round-trip tests (FR-12). |
| "Track record" marketing claim unverifiable | Trust/legal | Treat as landing-page content backed by real testimonials, not product scope. |
