# Method

## Corpus provenance

The corpus is the complete **USAID Files** publication at usaid.gov: **459 files** — 453 PDFs, 3 videos (MP4), 3 spreadsheets (XLSX) — retrieved December 2025. Every document page on this site links to its official usaid.gov URL; the Internet Archive's Wayback Machine holds snapshots should the originals change.

## Pipeline

1. **Extraction** — all 453 PDFs converted to text (page breaks preserved); metadata indexed per file (pages, words, date/sender hints, image-only and redaction flags). Image-only pages rendered and read visually where load-bearing.
2. **Exhaustive read** — every document read, collection by collection, with structured notes and cross-corpus search.
3. **Transcription** — the three videos transcribed locally (open-source Whisper model, CPU; no cloud processing), names corrected against the document record.
4. **Registry** — 50 findings with stable IDs, each carrying evidence citations into the corpus.
5. **Synthesis** — thematic chapters, a master timeline, and a quantified drift metric (mission-terms vs. reputation-terms across the portfolio's own documents).
6. **Narrative** — eight story arcs, each with act structure and evidence trail.

## Verification discipline

- Quotes are checked against extracted text before publication; redactions are preserved as redactions, never guessed.
- Where documents conflict (e.g., a campaign metric that changes between drafts), the conflict is reported, not smoothed.
- Internal working files (analyst notes, session logs) remain private; this public layer cites only published documents and registry findings.

## Limitations

See [About & limits](#/about). The short version: filename-derived metadata covers most but not all files; one video speaker remains unidentified; and all analysis on this site is AI-generated and not human-reviewed (see footer).

## External corroboration protocol (P1–P6, Dec 2026)

After the corpus analysis closed, we swept the outside world — journalism, scholarship, and partisan commentary — and recorded every hit against the findings. The protocol:

- **Six sweeps (P1–P6):** already-public documents (House Judiciary mirrors, GDI's methodology site, the Internews TPP report, NORC) · the Feb–Dec 2026 release-coverage wave · scholarly methods check (prebunking literature, via OpenAlex) · hostile counter-narrative sweep (Foundation for Freedom Online lineage, Daily Signal, NY Post) · personnel/revolving door · campaign outcomes.
- **Tiers:** A = mainstream news of record; B = trade/specialist press and independent investigators; C = partisan or advocacy outlets (both directions); D = scholarly/institutional. Every source gets a tier and a **stance** label: *corroborates / contextualizes / contests / hostile-critical*.
- **Rules:** external sources never replace the corpus as evidence; C-tier claims require a corpus document confirming the underlying fact; "corroborated" requires two independent tiers; every URL is archived (Internet Archive outage delayed some).
- **Negative results count:** e.g., the Arc 5 campaigns' claimed outcome numbers (13.6M reach, 773%, the 44%→83% survey) appear in **no** independent source — that absence is itself recorded as a finding.
- **Adjudication:** the strongest hostile reading (the "censorship industrial complex" framing) was tested against the documents: existence and secrecy *conceded*; the censorship characterization *contested* by the corpus and by independent files-readers; GDI funding requires precision (State funded GDI; USAID did not).

Statuses are shown as badges throughout the site using the **S/C/U key**: ⚖ **S — Supported** (green), **C — Contested** (red), **U — Uncovered** (gray), with the full report on the [External coverage](#/coverage) page. An article's source tier (A/B/C/D) is always shown as plain text next to the badge — the lettered badge itself is only ever the status.
