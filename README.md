<p align="center">
  <img src="assets/identity/emon-masthead-dark.svg#gh-dark-mode-only" alt="Md. Aktaruzzman Emon — Developer Portfolio header with EmOn monogram, CS undergraduate and open-source builder of privacy-first tools and practical software systems" width="760">
  <img src="assets/identity/emon-masthead.svg#gh-light-mode-only" alt="Md. Aktaruzzman Emon — Developer Portfolio header with EmOn monogram, CS undergraduate and open-source builder of privacy-first tools and practical software systems" width="760">
</p>

<p align="center">
  I learn by building working software—favoring local-first storage, verifiable behavior, and maintainable code.
</p>

<p align="center">
  <a href="https://my-portfolio0-1.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="#featured-projects">Featured Projects</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mdaktaruzzmanemon/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:mdaktaruzzman1156@gmail.com">Email</a>
</p>

---

## Featured Projects

### 1. [AUVYQ](https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension) — Privacy-First Ad Blocker & URL Threat Detector

<p>
  <a href="https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension#gh-dark-mode-only"><img src="assets/projects/auvyq-plate-dark.svg#gh-dark-mode-only" alt="AUVYQ diagram showing browser requests hitting a 14,347-rule DNR filter gate, with clean requests checked by IDN and local ML heuristics alongside an AES-GCM encrypted vault" width="760"></a>
  <a href="https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension#gh-light-mode-only"><img src="assets/projects/auvyq-plate.svg#gh-light-mode-only" alt="AUVYQ diagram showing browser requests hitting a 14,347-rule DNR filter gate, with clean requests checked by IDN and local ML heuristics alongside an AES-GCM encrypted vault" width="760"></a>
</p>

Chrome Manifest V3 extension that keeps all network filtering, threat scoring, and storage strictly on-device.

- **Offline-compiled filtering:** 10 DNR rulesets (14,347 rules counted from source) plus cosmetic and scriptlet shields.
- **Two-tier URL analysis:** IDN homograph normalization and deterministic heuristics paired with an advisory local ML classifier.
- **Security & test rigor:** `PBKDF2-SHA256` → `AES-GCM-256` vault, TUF-style artifact verification, zero runtime npm dependencies, and 59 Vitest suites.

**Stack:** TypeScript · Chrome MV3 · declarativeNetRequest · Web Crypto · Vitest · Playwright / axe-core<br>
**Status:** Active development (`v0.4.0`) · [View source →](https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension)

---

### 2. [Z.ai Chat Exporter](https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter) — Client-Side AI Conversation Archiving

<p>
  <a href="https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter#gh-dark-mode-only"><img src="assets/projects/zai-exporter-plate-dark.svg#gh-dark-mode-only" alt="Z.ai Chat Exporter diagram showing a virtualized chat scroll scraper feeding a client-side MV3 offscreen engine fanning out to PDF, DOCX, Markdown, HTML, JSON, and 4 additional formats" width="760"></a>
  <a href="https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter#gh-light-mode-only"><img src="assets/projects/zai-exporter-plate.svg#gh-light-mode-only" alt="Z.ai Chat Exporter diagram showing a virtualized chat scroll scraper feeding a client-side MV3 offscreen engine fanning out to PDF, DOCX, Markdown, HTML, JSON, and 4 additional formats" width="760"></a>
</p>

Chrome Manifest V3 extension that captures long, virtualized-scroll chats and exports documents completely in-browser.

- **Nine local export formats:** Selectable-text PDF, raster PDF, DOCX, Markdown, HTML, JSON, PNG, CSV, and TXT—with zero external network requests.
- **High-fidelity formatting:** Preserves complex tables, renders KaTeX equations cleanly, and supports optional client-side PII redaction.

**Stack:** JavaScript · Chrome MV3 (Offscreen API) · `pdf-lib` · `docx` · KaTeX (12 test files)<br>
**Status:** Paused at `v2.1.0` · [View source →](https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter)

---

### 3. [Scaneliq](https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner) — Offline-First Android Document Scanner

<p>
  <a href="https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner#gh-dark-mode-only"><img src="assets/projects/scaneliq-plate-dark.svg#gh-dark-mode-only" alt="Scaneliq diagram showing a cropped document scan frame with highlighted bilingual OCR band feeding into Kotlin Tesseract Bengali OCR, ML Kit Latin OCR, and SQLite FTS5 indexing" width="760"></a>
  <a href="https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner#gh-light-mode-only"><img src="assets/projects/scaneliq-plate.svg#gh-light-mode-only" alt="Scaneliq diagram showing a cropped document scan frame with highlighted bilingual OCR band feeding into Kotlin Tesseract Bengali OCR, ML Kit Latin OCR, and SQLite FTS5 indexing" width="760"></a>
</p>

Offline Android document scanner pairing native Bengali OCR and Latin OCR without cloud storage dependencies.

- **Dual on-device OCR:** Native Kotlin Tesseract bridge (`ben.traineddata`) for Bengali alongside Google ML Kit for Latin text, indexed in SQLite FTS5.
- **Transparent hardening pass:** Currently converting a 74-file static source audit (SQLite cascade updates, resized PDF OCR box scaling, and multi-page editor wiring) into regression tests.

**Stack:** Flutter · Dart · Kotlin (`tesseract4android`) · Google ML Kit · SQLite FTS5 · Riverpod (34 test files)<br>
**Status:** Active WIP (reliability & regression hardening) · [View source →](https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner)

---

### 4. [Food-Flow](https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-) — Expiry-Aware Food Rescue Platform *(Team Project)*

<p>
  <a href="https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-"><img src="assets/projects/foodflow-home.png" alt="Food-Flow homepage screenshot showing live rescue overview and surplus food sharing workflow" width="376"></a>
  <a href="https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-"><img src="assets/projects/foodflow-donor.png" alt="Food-Flow donor dashboard screenshot showing active food listings, expiry countdowns, and claim management" width="376"></a>
</p>

Collaborative university web platform connecting surplus food donors with NGOs and recipients before items expire.

- **Safe pickup workflows:** Expiry-tracked listings, concurrency-safe partial claims (`transaction.atomic()` + `select_for_update()`), and 8-character pickup verification codes.
- **My role:** Repository maintainer; authored the modernized Django 5 architecture, 5-app test suite, and technical documentation.

**Stack:** Python · Django 5 · SQLite · HTML / CSS · Vanilla JavaScript<br>
**Status:** Completed academic team project (Nov 2026) · [View source →](https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-)

---

## Technologies & Focus

**Demonstrated in Projects**
- **Languages:** TypeScript, JavaScript, Dart, Python, Kotlin, SQL
- **Application & Web:** Chrome Extensions (MV3), Flutter / Android, Django 5, HTML / CSS
- **Data & Tooling:** SQLite (FTS5), relational schema design, Git, GitHub Actions, Vitest, Linux
- **Security & Privacy:** DNR network filtering, Web Crypto (`PBKDF2`, `AES-GCM`), local-first architecture

**Studying & Foundations**
- C, C++, Java · Systems programming · Data structures & algorithms · Defensive security fundamentals

---

## Currently Working On

- **Scaneliq** — resolving documented SQLite cascade, OCR coordinate-scaling, and viewer/editor defects with regression tests.
- **AUVYQ** — refining filter-compilation pipelines and TUF-style update artifact verification.
- **CS Foundations** — implementing core data structures and algorithms from scratch in C and C++ alongside B.Sc. CSE coursework at UAP.

---

## Additional Projects

- **[Database-Project (DRMS)](https://github.com/md-aktaruzzman-emon/Database-Project)** — 14-table SQL Server relational schema for disaster-relief coordination (DDL, seed data, integrity constraints, analytic queries, and static schema browser).
- **[My-journey-of-learning-DSA-](https://github.com/md-aktaruzzman-emon/My-journey-of-learning-DSA-)** — From-scratch C and C++ implementations of arrays, singly/doubly linked lists, stacks, queues, circular queues, min/max heaps, and binary trees.

---

## Contact

[Portfolio](https://my-portfolio0-1.vercel.app/) &nbsp;·&nbsp; [GitHub](https://github.com/md-aktaruzzman-emon) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/mdaktaruzzmanemon/) &nbsp;·&nbsp; [mdaktaruzzman1156@gmail.com](mailto:mdaktaruzzman1156@gmail.com)
