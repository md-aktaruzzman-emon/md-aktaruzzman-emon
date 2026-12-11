<p align="center">
  <img src="assets/identity/emon-masthead.svg#gh-light-mode-only" alt="EmOn Engineering Fieldbook masthead: monogram, name Md. Aktaruzzman Emon, tagline Engineering ideas into working systems, with links and publication index" width="840">
  <img src="assets/identity/emon-masthead-dark.svg#gh-dark-mode-only" alt="EmOn Engineering Fieldbook dark-mode masthead: monogram, name EmOn, tagline Engineering ideas into working systems, and section index" width="840">
</p>

<h3 align="center">Md. Aktaruzzman Emon</h3>
<p align="center"><em>Engineering ideas into working systems.</em></p>
<p align="center"><sub>Computer Science Undergraduate · Software Engineering · Systems · Privacy & Security</sub></p>
<p align="center">
  <a href="https://my-portfolio0-1.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/md-aktaruzzman-emon">GitHub</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mdaktaruzzmanemon/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:mdaktaruzzman1156@gmail.com">Email</a>
</p>

### Selected Work

| # | Project | One line | Source |
| :--: | :-- | :-- | :-- |
| **01** | **Scaneliq** — local-first document scanner & searchable-PDF studio | Bengali + Latin OCR, on-device vault, Flutter/Android | [repo](https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner) |
| **02** | **AUVYQ** — privacy-first ad blocker & threat detector | MV3 network + cosmetic filtering, on-device scoring, TypeScript | [repo](https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension) |
| 03 | Z.ai Chat Exporter — AI chat → PDF / DOCX / Markdown, in-browser | 9 formats, zero data leaves the browser | [repo](https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter) |
| 04 | Food-Flow — expiry-aware food rescue platform (team project) | Django 5, concurrency-safe claims, real screenshots below | [repo](https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-) |

---

## `00` — Philosophy

I build small, complete tools instead of collecting technologies — most starting from a one-sentence need: *scan a Bengali document and search it later*, *export this chat as a real PDF*, *block ads without handing my traffic to anyone*. The common pattern is deliberate: local-first storage, offline-capable logic, data that stays on the user's device. And because one of my projects once shipped documented features that didn't actually work, I verify claims against source before I make them — a feature exists when the code runs it, not when a document mentions it.

---

## `01` — The Engineering Map

<p align="center">
  <img src="assets/diagrams/engineering-map.svg#gh-light-mode-only" alt="Engineering map: four domain boxes — product engineering, browser systems and privacy, data engineering, computing foundations — each listing its repositories, connected to a central circle of shared principles: reliability, maintainability, privacy, data integrity, usability" width="780">
  <img src="assets/diagrams/engineering-map-dark.svg#gh-dark-mode-only" alt="Engineering map (dark mode): four domain boxes — product engineering, browser systems and privacy, data engineering, computing foundations — connected to a central circle of shared principles" width="780">
</p>

Four working areas, the repositories representing each, and the five principles every project orbits: **Reliability · Maintainability · Privacy · Data Integrity · Usability**.

---

## `02` — Case Files

### Case 01 · Scaneliq

<p>
  <img src="assets/projects/scaneliq-plate.svg#gh-light-mode-only" alt="Scaneliq identity plate: a scanned document page with text lines being recognised, one line highlighted as OCR output, labelled extracted text, searchable in PDF, BN + EN" width="740">
  <img src="assets/projects/scaneliq-plate-dark.svg#gh-dark-mode-only" alt="Scaneliq identity plate (dark mode): scanned document page with OCR text extraction lines labelled searchable in PDF, BN + EN" width="740">
</p>

**Local-first document scanner & PDF studio** — Flutter · Dart · Kotlin · Tesseract OCR + ML Kit · SQLite FTS5

Mainstream scanner apps handle Latin well, Bengali poorly, and default to someone else's cloud. Scaneliq scans on-device with dual OCR (Bengali via a native Kotlin Tesseract bridge, Latin via ML Kit) and stores pages in a searchable SQLite vault. Solo project; actively developed. → [source](https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner)

### Case 02 · AUVYQ

<p>
  <img src="assets/projects/auvyq-plate.svg#gh-light-mode-only" alt="AUVYQ identity plate: network requests flowing toward a DNR filter bar; blocked requests stop as blue dots, allowed requests pass through as dashed lines" width="740">
  <img src="assets/projects/auvyq-plate-dark.svg#gh-dark-mode-only" alt="AUVYQ identity plate (dark mode): network requests flowing toward a DNR filter bar with blocked and allowed request paths" width="740">
</p>

**Ad blocker, tracker shield & URL threat detector** — TypeScript · Chrome Manifest V3 · declarativeNetRequest · client-side ML

An ad blocker that makes every filtering decision on the user's device. Upstream filter lists are compiled offline into 10 DNR rulesets (14,347 rules, counted from source) plus per-site cosmetic filters; a two-tier URL detector — deterministic heuristics plus a hash-verified, advisory-only ML classifier — warns about suspicious links. Solo project; zero runtime dependencies; actively developed. → [source](https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension)

### Case 03 · Z.ai Chat Exporter

<p>
  <img src="assets/projects/zai-exporter-plate.svg#gh-light-mode-only" alt="Z.ai Chat Exporter identity plate: a conversation thread flowing through a client-side pipeline node into format blocks for PDF, DOCX, Markdown, HTML and JSON" width="740">
  <img src="assets/projects/zai-exporter-plate-dark.svg#gh-dark-mode-only" alt="Z.ai Chat Exporter identity plate (dark mode): conversation thread flowing through an offscreen pipeline into PDF, DOCX, Markdown, HTML and JSON blocks" width="740">
</p>

**AI conversation export tool — nine formats, generated in-browser** — JavaScript · Chrome MV3 · pdf-lib · docx · KaTeX

Chat archives live in a browser tab and vanish with it. This extension captures a conversation — surviving virtualized scrolling and site redesigns — and renders it entirely client-side into PDF, DOCX, Markdown, HTML, JSON and more, with math preserved as real math. No third-party service sees a byte. Solo project; paused at v2.1.0. → [source](https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter)

### Case 04 · Food-Flow

<p>
  <img src="assets/projects/foodflow-home.png" alt="Food-Flow homepage screenshot: live rescue metrics and food-sharing intro section" width="740">
</p>
<p>
  <img src="assets/projects/foodflow-donor.png" alt="Food-Flow donor dashboard screenshot: listings table with expiry countdowns and claims management" width="740">
</p>

**Community food rescue platform — a collaborative academic project** — Python · Django 5 · SQLite · vanilla JS

Connects donors with surplus food to NGOs and individuals before it expires: listings carry pickup windows, recipients make concurrency-safe partial claims, and an 8-character pickup code verifies each rescue. A university team project — I maintain the repository and authored the modernized codebase, its test suite and documentation. Completed Nov 2026. → [source](https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-)

---

## `03` — Technical Index

| Group | In my projects | Learning |
| :-- | :-- | :-- |
| **Programming languages** | Dart, TypeScript, JavaScript, Python, Kotlin, SQL | C, C++, Java |
| **Application & web** | Flutter, Django 5, Android, HTML/CSS, Chrome extension APIs | responsive web patterns |
| **Database & systems** | SQLite (FTS5), relational schema design, Linux, Git, GitHub Actions | systems programming in C/C++ |
| **Security & privacy** | Manifest V3 network filtering, client-side crypto (PBKDF2, AES-GCM), local-first design, defensive security | secure development fundamentals |

---

## `04` — Workbench

*As of Dec 2026.*

- **Scaneliq** — reliability pass: turning the repair-report findings into regression tests
- **AUVYQ** — filter-pipeline refinement and signed-update infrastructure
- **Foundations** — data structures & algorithms in C/C++ ([DSA journey](https://github.com/md-aktaruzzman-emon/My-journey-of-learning-DSA-))
- **Coursework** — B.Sc. CSE, University of Asia Pacific, Dhaka

---

## `05` — Archive

- [Database-Project](https://github.com/md-aktaruzzman-emon/Database-Project) — **DRMS**: a 14-table relational schema (DDL, seed data, integrity constraints) for disaster-relief coordination, with a static schema browser
- [My-journey-of-learning-DSA-](https://github.com/md-aktaruzzman-emon/My-journey-of-learning-DSA-) — C/C++ implementations of core structures: arrays, linked lists, stacks, queues, heaps, binary trees

---

## `06` — Contact

- **Portfolio** — [my-portfolio0-1.vercel.app](https://my-portfolio0-1.vercel.app/)
- **GitHub** — [md-aktaruzzman-emon](https://github.com/md-aktaruzzman-emon)
- **LinkedIn** — [Md. Aktaruzzman Emon](https://www.linkedin.com/in/mdaktaruzzmanemon/)
- **Email** — [mdaktaruzzman1156@gmail.com](mailto:mdaktaruzzman1156@gmail.com)

<sub>EmOn — Engineering Fieldbook. Claims on this page were checked against source; detailed documentation lives in each repository.</sub>
