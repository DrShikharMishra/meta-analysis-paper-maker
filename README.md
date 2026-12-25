# Meta-analysis Paper Maker — Phase 1 Prototype

Harsha's project; Noor helping. Clickable single-page prototype for Harsha to test.
Demo/local data only — no real logins, email invites, private PDFs, or AI extraction.

## What works
- Intake (PICO), title page with APA title-case helper + 250-character counter
- Keywords with 5–10 counter
- Co-author forms, ordering, ICMJE evidence log + attestation (no auto-rank)
- Acknowledgements / funding / COI / ethics declarations
- Screening import (.nbib / RIS / BibTeX, parsed client-side), Include/Exclude/Maybe, auto PRISMA counts
- Editable extraction sheet (log OR + SE), live forest + funnel plots, random-effects pooled OR, Q, I², τ²
- Manuscript section editors with word counts, final preview
- Real .docx export generated in the browser

## Run locally
Open `index.html`, or serve: `python3 -m http.server 8000` then http://localhost:8000

## Phase 2 (needs backend — GitHub Pages alone cannot do this)
Accounts + email invites, server-enforced role permissions, PDF storage,
blinded dual screening with conflict resolution, AI extraction as labelled
suggestions with provenance + human verification, adviser comments/approvals,
audit history. Suggested: Supabase/Firebase or a small custom API behind the
static frontend; API keys never in the browser.

## Status
Temporary test deployment under shimis's GitHub (DrShikharMishra) so Harsha
can test now: https://drshikharmishra.github.io/meta-analysis-paper-maker/
This is Harsha's project. Plan: transfer/merge into Harsha's GitHub
(dr-harshawardhan), shimis as collaborator, once his repo access works.
If Harsha wants this temporary deployment taken down, it comes down.
