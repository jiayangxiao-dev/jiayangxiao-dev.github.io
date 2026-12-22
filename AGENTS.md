# AGENTS.md — AI Maintenance Protocol for `jiayangxiao-dev.github.io`

This repository hosts **Jiayang Xiao's** bilingual (English default + Chinese `/zh/`) academic & engineering portfolio built on **AcademicPages (Jekyll)** and deployed via **GitHub Pages**.

---

## 1. Core Principles (Single Source of Truth)
- **Master CV Source**: `../01_CV_Master/Jiayang_Xiao_CV_Master.tex` is the authoritative Single Source of Truth (SSOT).
- Whenever Jiayang provides a new paper, TA assignment, internship, award, GPA update, or LinkedIn URL:
  1. Update `../01_CV_Master/Jiayang_Xiao_CV_Master.tex` and recompile `Jiayang_Xiao_CV_Master.pdf` (must fit cleanly on 2 pages).
  2. Copy the updated PDF to `files/Jiayang_Xiao_CV_Master.pdf` inside this repository.
  3. Propagate the exact same verified update to **both** the English pages and the Chinese `/zh/` pages below.

---

## 2. Repository Map (Files Maintained by AI)
- `_config.yml` — Site title, sidebar author profile (`images/profile.jpg`), verified links (Google Scholar, ORCID, GitHub, email, LinkedIn), publication categories (`manuscripts`, `conferences`, `patents`), and `exclude:` list blocking template demo files.
- `_data/navigation.yml` — Top bar links: `Publications`, `Teaching`, `CV`, `中文`.
- **English Pages (Default)**:
  - `_pages/about.md` (`/`)
  - `_pages/publications.html` (`/publications/`) — pulls dynamically from `_publications/`
  - `_pages/teaching.html` (`/teaching/`) — pulls dynamically from `_teaching/`
  - `_pages/cv.md` (`/cv/`)
- **Chinese Pages (`/zh/`)**:
  - `_pages/zh-about.md` (`/zh/`)
  - `_pages/zh-publications.md` (`/zh/publications/`)
  - `_pages/zh-teaching.md` (`/zh/teaching/`)
  - `_pages/zh-cv.md` (`/zh/cv/`)
- **Collections**:
  - `_publications/` — One Markdown file per paper or patent (`category: manuscripts | conferences | patents`).
  - `_teaching/` — One Markdown file per teaching appointment.
- **Static Assets**:
  - `images/profile.jpg` — Portrait photo displayed in the left sidebar.
  - `files/Jiayang_Xiao_CV_Master.pdf` — Downloadable 2-page English Master CV.

---

## 3. Standing Rules & Guardrails
- **Degree Title**: Always list ASU degree as **Master of Science in Computer Engineering (M.S.)**.
- **Future Internet (2026) Authorship**: List as **First & Corresponding Author** — do NOT add co-first-author notes.
- **Privacy**: NEVER publish sensitive personal identifiers (government IDs, ASU student ID, DOB, street address, or private phone number) in this public repository.
- **Bilingual Sync**: Every English page must retain its top-right Chinese toggle link (`/zh/...`), and every Chinese page must retain its top-right English toggle link (`/...`).
- **Deployment Workflow**: The owner uses **GitHub Desktop** (no Git CLI). After AI finishes editing files locally, instruct the owner to click **Commit to master** → **Push origin** in GitHub Desktop.
