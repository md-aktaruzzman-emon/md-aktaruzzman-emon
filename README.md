<p align="center">
  <img src="assets/identity/emon-masthead.svg#gh-light-mode-only" alt="Md. Aktaruzzman Emon — Software Engineering Portfolio header with EmOn monogram, B.Sc. in CSE at University of Asia Pacific (Class of 2029), and focus areas" width="860">
  <img src="assets/identity/emon-masthead-dark.svg#gh-dark-mode-only" alt="Md. Aktaruzzman Emon — Software Engineering Portfolio header (dark theme) with EmOn monogram, B.Sc. in CSE at University of Asia Pacific (Class of 2029), and focus areas" width="860">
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

### 1. AUVYQ — Privacy-First Ad Blocker & URL Threat Detector

<p>
  <a href="https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension">
    <img src="assets/projects/auvyq-plate.svg#gh-light-mode-only" alt="AUVYQ architecture diagram showing three on-device stages: DNR and cosmetic gate (14,347 rules), two-tier URL threat detector with IDN checks and local ML, and PBKDF2/AES-GCM encrypted vault" width="840">
    <img src="assets/projects/auvyq-plate-dark.svg#gh-dark-mode-only" alt="AUVYQ architecture diagram (dark theme) showing three on-device stages: DNR and cosmetic gate (14,347 rules), two-tier URL threat detector with IDN checks and local ML, and PBKDF2/AES-GCM encrypted vault" width="840">
  </a>
</p>

Chrome Manifest V3 extension that keeps all network filtering and threat scoring strictly on-device. Compiles upstream filter lists offline into 10 DNR rulesets (14,347 rules counted from source) alongside cosmetic/scriptlet filtering, IDN homograph normalization, a two-tier URL detector (deterministic heuristics plus an advisory local ML classifier), PBKDF2-SHA256 / AES-GCM-256 vault storage, and TUF-style update artifact verification.

- **Stack:** TypeScript · Chrome Manifest V3 · declarativeNetRequest · Web Crypto · Vitest (59 test suites) · Playwright / axe-core
- **Status:** Active development (`v0.4.0`, zero runtime npm dependencies) · **Source:** [AUVYQ-ad-blocker-Extension](https://github.com/md-aktaruzzman-emon/AUVYQ-ad-blocker-Extension)

---

### 2. Z.ai Chat Exporter — Client-Side AI Conversation Archiving

<p>
  <a href="https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter">
    <img src="assets/projects/zai-exporter-plate.svg#gh-light-mode-only" alt="Z.ai Chat Exporter architecture diagram showing virtualized DOM scraping, offscreen pdf-lib/docx/KaTeX rendering, and 9 local export formats" width="840">
    <img src="assets/projects/zai-exporter-plate-dark.svg#gh-dark-mode-only" alt="Z.ai Chat Exporter architecture diagram (dark theme) showing virtualized DOM scraping, offscreen pdf-lib/docx/KaTeX rendering, and 9 local export formats" width="840">
  </a>
</p>

Chrome Manifest V3 extension that captures long, virtualized-scroll AI conversations and renders them entirely in-browser with zero external network requests. Exports to 9 formats (selectable-text PDF, raster PDF, DOCX, Markdown, HTML, JSON, PNG, CSV, TXT) with structured table layout, KaTeX math rendering, and optional PII redaction.

- **Stack:** JavaScript · Chrome Manifest V3 (Offscreen API) · pdf-lib · docx · KaTeX (12 test files)
- **Status:** Paused at `v2.1.0` · **Source:** [Z.ai-Chat-Exporter](https://github.com/md-aktaruzzman-emon/Z.ai-Chat-Exporter)

---

### 3. Scaneliq — Offline-First Android Document Scanner

<p>
  <a href="https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner">
    <img src="assets/projects/scaneliq-plate.svg#gh-light-mode-only" alt="Scaneliq architecture diagram showing local document capture, dual Bengali Tesseract Kotlin bridge and ML Kit Latin OCR, and SQLite FTS5 indexing under reliability hardening" width="840">
    <img src="assets/projects/scaneliq-plate-dark.svg#gh-dark-mode-only" alt="Scaneliq architecture diagram (dark theme) showing local document capture, dual Bengali Tesseract Kotlin bridge and ML Kit Latin OCR, and SQLite FTS5 indexing under reliability hardening" width="840">
  </a>
</p>

Android document scanner focused on offline Bengali and English OCR without cloud dependencies. Pairs a native Kotlin Tesseract bridge (`ben.traineddata`) with Google ML Kit for Latin text, SQLite FTS5 full-text indexing, and local PDF export. Currently undergoing a reliability pass driven by a full 74-file static source audit (fixing SQLite cascade updates, resized PDF OCR coordinate alignment, and multi-page editor persistence).

- **Stack:** Flutter · Dart · Kotlin (`tesseract4android`) · Google ML Kit · SQLite FTS5 · Riverpod (34 test files)
- **Status:** Active work in progress (reliability & regression-test hardening) · **Source:** [Scaneliq-Doc-Scanner](https://github.com/md-aktaruzzman-emon/Scaneliq-Doc-Scanner)

---

### 4. Food-Flow — Expiry-Aware Food Rescue Platform *(Team Project)*

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-">
        <img src="assets/projects/foodflow-home.png" alt="Food-Flow homepage screenshot showing live rescue overview and surplus food sharing workflow" width="100%">
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-">
        <img src="assets/projects/foodflow-donor.png" alt="Food-Flow donor dashboard screenshot showing active food listings, expiry countdowns, and claim management" width="100%">
      </a>
    </td>
  </tr>
</table>

Collaborative university web platform connecting surplus food donors with recipients and NGOs before items expire. Supports pickup windows, concurrency-safe partial claims (`transaction.atomic()` + `select_for_update()`), and 8-character pickup verification codes. Built as a team project—I maintain the repository and authored the modernized Django architecture, 5-app test suite, and documentation.

- **Stack:** Python · Django 5 · SQLite · HTML/CSS · Vanilla JavaScript
- **Status:** Completed academic team project (Nov 2026) · **Source:** [Food-Flow-Wabside-](https://github.com/md-aktaruzzman-emon/Food-Flow-Wabside-)

---

## Technologies & Focus

| Area | Demonstrated in Projects | Studying & Foundations |
| :--- | :--- | :--- |
| **Languages** | TypeScript, JavaScript, Dart, Python, Kotlin, SQL | C, C++, Java |
| **Application & Web** | Chrome Extensions (MV3), Flutter / Android, Django 5, HTML / CSS | Responsive & accessible UI patterns |
| **Data & Tooling** | SQLite (FTS5), Relational Schema Design, Git, GitHub Actions, Vitest, Linux | Systems programming in C/C++ |
| **Security & Privacy** | DNR network filtering, Web Crypto (`PBKDF2`, `AES-GCM`), local-first design | Defensive security & secure coding fundamentals |

---

## Currently Working On

- **Scaneliq** — resolving documented SQLite cascade, OCR coordinate-scaling, and viewer/editor defects with regression tests.
- **AUVYQ** — refining filter-compilation pipelines and TUF-style update artifact verification.
- **CS Foundations** — implementing core data structures and algorithms from scratch in C and C++ alongside B.Sc. CSE coursework at UAP.

---

## Additional Projects

- **[Database-Project (DRMS)](https://github.com/md-aktaruzzman-emon/Database-Project)** — 14-table SQL Server relational database schema for disaster-relief resource coordination, with DDL, seed data, integrity constraints, analytic queries, and a static schema browser.
- **[My-journey-of-learning-DSA-](https://github.com/md-aktaruzzman-emon/My-journey-of-learning-DSA-)** — From-scratch C and C++ implementations of arrays, singly/doubly linked lists, stacks, queues, circular queues, min/max heaps, and binary trees.

---

## Contact

[Portfolio](https://my-portfolio0-1.vercel.app/) &nbsp;·&nbsp; [GitHub](https://github.com/md-aktaruzzman-emon) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/mdaktaruzzmanemon/) &nbsp;·&nbsp; [mdaktaruzzman1156@gmail.com](mailto:mdaktaruzzman1156@gmail.com)
