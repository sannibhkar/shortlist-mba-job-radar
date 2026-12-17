# Implementation Plan — Shortlist (MBA Off-Campus Job Radar, Android)

> **Origin:** Initial 6-phase engineering blueprint approved prior to writing a single line of code, executed through AI-driven Product & Project Management ("vibe coding") in **Google Antigravity**.  
> **Evolution Note:** Following `v1.0.0` (Phases 1–6), real-device dogfooding drove rapid iterative releases through **`v1.4.0`**: simplifying navigation, auto-bundling the 100-company dataset, moving API keys silently into encrypted local storage (`local.properties` -> `BuildConfig` -> Android Keystore), adding OpenWebNinja JSearch + Jooble India + 20 Indian portals + 17 ATS platforms, adding an experience-range slider, upgrading resume parsing (education, exhaustive skills, past roles, All Regions default), removing the filter drag-handle dash for punch-hole displays, and shipping a resizable **Material You** home screen widget.

---

## 1. Environment & Official API Decisions

### Toolchain
- **JDK:** OpenJDK 17
- **Android SDK:** API 35 (`compileSdk = 35`, `targetSdk = 35`, `minSdk = 26`)
- **Build System:** Gradle Kotlin DSL + Version Catalog (`libs.versions.toml`)

### Verified Official / Licensed Data Sources (Zero Scraping)
1. **Gemini API (`generativelanguage.googleapis.com/v1beta`)**
   - Used for structured JSON resume extraction (PDF/DOCX/JPG/PNG) and one-time job description analysis & 0–100 fit scoring.
   - Enforces strict anti-hallucination prompting (`"Not mentioned"` when unstated).
2. **JSearch API (OpenWebNinja / RapidAPI — Google for Jobs Index)**
   - Surfaces Indian listings indexed from LinkedIn, Glassdoor, Indeed India, IIMjobs, Foundit, Cutshort, Shine, Hirist, Apna, and company career sites.
   - Reads rate-limit response headers and enforces daily/monthly quota pacing.
3. **Jooble India API (`in.jooble.org`)**
   - Surfaces Indian MBA, Management Trainee, and internship listings across Internshala, Foundit, Hirist, Workday, SAP SuccessFactors, Oracle Recruiting, iCIMS, Zoho Recruit, and Workable.
4. **Adzuna India API (`api.adzuna.com`)**
   - Optional Indian job search integration behind quota guardrails.
5. **Keyless Public ATS & Remote Feeds**
   - **Greenhouse**, **Lever**, **Ashby**, **SmartRecruiters**, **Remotive**, and **Himalayas** behind a unified `JobSource` interface with full failure isolation.
6. **Direct Portal Search Links & Android Share Target (`ACTION_SEND`)**
   - One-tap pre-filled Chrome Custom Tab search links across **20 Indian portals** and **17 ATS platforms**.
   - Registered as an Android Share Target for saving shared LinkedIn/WhatsApp posts, job links, or Google Forms directly into the feed.

---

## 2. Architecture & Security

- **Pattern:** Single-activity Jetpack Compose app, Material 3 (`dynamicLightColorScheme` / `dynamicDarkColorScheme` + fallback palette), MVVM + Repository layer.
- **Local Persistence:**
  - **Room (SQLite v1 -> v4 migrations):** `jobs`, `job_source_links` (preserving all source links on deduplication), `companies`, and `quota_logs`.
  - **DataStore + Android Keystore (`AES-256-GCM`):** Encrypts API keys locally; persists last active `JobFilterState` for the home screen widget.
  - **Zero-Secret VCS Policy:** `local.properties`, `keystore.properties`, and `.jks` keystores are git-ignored and excluded from source control.
- **Performance & Pagination:** Room `@RawQuery` + Paging 3 (`PAGE_SIZE = 50`) + deterministic `ExperienceRangeParser` integer bounds (`min_exp_years`, `max_exp_years`) for instant local sorting/filtering across 1,000+ stored jobs.
- **On-Device PII Redaction:** Strips emails, phone numbers, and street/PIN addresses from PDF/DOCX text before requesting confirmation to invoke Gemini (with explicit privacy warning for JPG/PNG images).

---

## 3. UI & Design System

- **Material You Dynamic Color** with light/dark system theme parity, 48dp+ touch targets, scalable typography, and adaptive squircle launcher icon + 1s launch zoom splash.
- **Core Surfaces:**
  1. **Home:** Dual-path selector (*Upload Resume* & *Search Manually*) with automatic state reset on return.
  2. **Upload Resume:** PDF/DOCX/JPG/PNG extraction, PII confirmation dialog, multi-line editable Education, Multi-select MBA Specializations, Experience, exhaustive Skills, Industries, Past Roles, and Default **All Regions** location multi-select.
  3. **Search Manually:** Fresher / Experienced selector, searchable location multi-select, MBA Specializations dropdown, and Full-time / Internship / Management Trainee types.
  4. **Job Openings:** Labeled **Filters**, **Sort**, **Refresh**, **Portals**, and **Companies** controls; search bar; quick filter chips; 50-per-page pagination; punch-hole-safe Filter & Portal bottom sheets (`dragHandle = null`, `statusBarsPadding()`), and Experience slider (`1–12+ yrs`).
  5. **Job Details:** Extracted details, match score & one-line reason, partial-description notice, **All Source Links**, prominent **Apply on [Source]** CTA in Chrome Custom Tabs, `"Did you apply?"` return prompt, and one-tap Portal/ATS links.
  6. **Target Companies:** Pre-loaded 100-company MBA recruiter dataset with automated ATS coverage detection (`Auto-covered` vs `Manual check`).
  7. **Material You Home Screen Widget:** Resizable `RemoteViews` + `RemoteViewsService` widget (`values-v31` dynamic tokens) adapting font sizes/density (`COMPACT` / `MEDIUM` / `EXPANDED`), synced with the last active app filter, with one-tap WorkManager refresh.

---

## 4. Phased Build & Verification Lifecycle

- **Phase 1 — App Shell, Theme, Navigation & List/Detail:** Gradle setup, Material You theme, Room schema, Paging 3 shell, Chrome Custom Tabs + return prompt, unit/DAO tests.
- **Phase 2 — Real Job Sources, Deduplication & Filters:** `JobSource` isolation, JSearch/Adzuna/ATS sources, cross-source `JobDeduplicator`, `JobQueryBuilder`, MockWebServer tests.
- **Phase 3 — Recruiter Dataset & ATS Coverage:** Pure-Kotlin `.xlsx` / `.csv` parser, 100-company list import, `AtsDetector`, Coverage UI, parser & detector tests.
- **Phase 4 — Manual Search, Resume Upload, PII Redaction & AI Scoring:** Keystore encryption, PDF/DOCX extractors, `PiiRedactor`, Gemini Flash client + `LocalResumeParser`, scoring unit tests.
- **Phase 5 — Share Target, WorkManager & Notifications:** `ACTION_SEND` parsing screen, 6-hour background refresh worker, strong-match notification channel, WorkManager tests.
- **Phase 6 — Production Hardening, Widget & Signed APK (`v1.0.0` -> `v1.4.0`):** Removal of all dev test seeds, Jooble India + 37 Portal/ATS normalization, experience slider, punch-hole cutout fix, Material You home widget, full `testDebugUnitTest` (**26/26 passing**), `lintDebug`, and signed release APK (`apksigner` verified).
