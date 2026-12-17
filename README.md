<div align="center">

<img src="docs/shortlist-icon.svg" alt="Shortlist — MBA Off-Campus Job Radar Icon" width="124" height="124" />

# Shortlist — MBA Off-Campus Job Radar (Android)

**Built with Zero Prior Coding Knowledge via AI-Driven Product Management ("Vibe Coding") in Google Antigravity**

[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2026--35)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Kotlin-Jetpack%20Compose%20%2B%20Material%20You-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Release](https://img.shields.io/badge/Release-v1.4.0%20Signed%20APK-1E3A8A?style=for-the-badge)](https://github.com/sannibhkar/shortlist-mba-job-radar/releases/tag/v1.4.0)
[![AI Engine](https://img.shields.io/badge/AI-Gemini%20Flash%20%2B%20Google%20Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![Role Focus](https://img.shields.io/badge/Author-MBA%20Project%20Management%20Student-0F766E?style=for-the-badge)](#about-the-builder--project-management-case-study)

*A native, privacy-first Android application built by an **MBA Project Management college student** with **zero prior coding experience**—aggregating Indian off-campus MBA openings across **20+ job portals**, **17+ ATS hiring systems**, and **100+ target recruiters**, ranking matches against a redacted resume or manual filters, and updating a resizable **Material You** home screen widget.*

[Architecture & Implementation Plan](docs/IMPLEMENTATION_PLAN.md) • [Download APK (`v1.4.0` Release)](https://github.com/sannibhkar/shortlist-mba-job-radar/releases/tag/v1.4.0) • [Vibe-Coding Prompt Playbook](#vibe-coding-playbook-how-i-built-this-with-google-antigravity) • [LinkedIn Showcase Copy](docs/LINKEDIN_POST.md)

</div>

---

## About the Builder & Project Management Case Study

I am a **college student pursuing an MBA in Project Management** in India with **no prior coding background**. Like many MBA students exploring off-campus opportunities, I found myself spending hours switching between 20+ fragmented job portals, corporate career pages, WhatsApp/LinkedIn forwards, and manual trackers—often running into duplicate listings and expired roles.

Rather than relying on manual spreadsheets, I approached this as an **end-to-end Product & Project Management build**—using structured prompts and **vibe coding in Google Antigravity** to translate clear product specs, user flows, governance constraints, and physical-device QA into a shipping Android application across **4 iterative releases (`v1.0.0` -> `v1.4.0`)**.

*(Full blueprint available in [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md).)*

### Core Project & Product Management Competencies Applied
- **Requirements Engineering & Chartering:** Defined strict functional specs, non-functional privacy constraints, legal compliance boundaries (zero unauthorized scraping, zero login automation), and an explicit 6-phase delivery plan with gate reviews before writing code.
- **Agile Iterative Delivery & Release Management:** Executed phased increments (`v1.0.0` MVP -> `v1.1.0` streamlined UX & bundled 100-company Excel dataset -> `v1.2.0` multi-API integration & experience slider -> `v1.3.0` enhanced resume extraction & 37-platform portal/ATS normalization -> `v1.4.0` punch-hole cutout fix & resizable Material You home widget).
- **Risk Management & Data Governance:** Enforced local on-device **PII redaction** (emails, phone numbers, street/PIN addresses) prior to LLM transmission, explicit consent warnings for image resumes, encrypted key storage via **Android Keystore (`AES-256-GCM`)**, API quota pacing, and strict `"Not mentioned"` anti-hallucination rules.
- **User Acceptance Testing (UAT) & Continuous Defect Triage:** Dogfooded every APK on a physical Android phone and resolved real-world defects through structured feedback—including bottom-sheet drag-handle overlap with punch-hole cameras, resume parser section truncation, overly strict local scoring thresholds hiding portal snippets, and experience-range SQL filtering.

---

## Product Showcase (Actual Device Screenshots — v1.4.0)

### 1. Adaptive Onboarding, Resume Intelligence & Manual Search
| Home & Path Selection | Resume Parsing & Privacy Controls | Manual MBA Search Configurator |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01_home.png" alt="Shortlist Home Screen" width="250"/> | <img src="docs/screenshots/02_resume_upload.png" alt="Upload Resume Screen" width="250"/> | <img src="docs/screenshots/03_manual_search.png" alt="Search Manually Screen" width="250"/> |
| Dynamic Material You launch splash & clean dual-mode selector (**Upload Resume** vs **Search Manually**) with automatic state reset on return. | Supports **PDF, DOCX, JPG, PNG**; strips contact PII locally on documents; extracts full Education, exhaustive Skills, Past Roles, and defaults to **All Regions**. | Multi-select Indian hubs/custom cities, 16 MBA specializations dropdown, job types (Full-time / Internship / MT), and Experience selection. |

### 2. Multi-Source Openings Feed, Punch-Hole-Safe Filters & 37 Portal/ATS Integrations
| Ranked Openings Feed | Clean Filter Sheet & Experience Slider | 20 Indian Portals + 17 ATS Platforms |
| :---: | :---: | :---: |
| <img src="docs/screenshots/04_job_openings.jpg" alt="Job Openings Feed" width="250"/> | <img src="docs/screenshots/05_filters.png" alt="Filters Bottom Sheet" width="250"/> | <img src="docs/screenshots/06_portals_and_ats.jpg" alt="Indian Job Portals and ATS Platforms" width="250"/> |
| Culminates APIs & company ATS boards with clear source pills, Target List tags, 0–100% match badges, 50-per-page pagination, and labeled **Filters / Sort / Refresh / Portals / Companies** buttons. | Drag-handle dash removed (`dragHandle = null`) with `statusBarsPadding()` for punch-hole displays; includes date windows, work mode, experience slider (`1–12+ yrs`), location search, and source pills. | One-tap pre-filled Chrome Custom Tab searches across **20 Indian portals** and **17 company ATS systems** alongside automated API indexing. |

### 3. Fact-Checked Job Details & Scalable Material You Home Widget
| Extracted Facts & Direct Apply | Resizable Material You Widget |
| :---: | :---: |
| <img src="docs/screenshots/07_job_details.jpg" alt="Job Details Screen" width="260"/> | <img src="docs/screenshots/08_material_you_widget.jpg" alt="Material You Home Widget" width="260"/> |
| Displays structured Domain, Experience, MBA Requirement, Key Skills, Salary, and Deadline (`"Not mentioned"` if unstated) plus direct **Apply on [Portal/ATS]** in Chrome Custom Tabs. | Uses Android 12+ dynamic wallpaper color tokens (`values-v31`), scales typography/density across `COMPACT` / `MEDIUM` / `EXPANDED` sizes, syncs with the last selected app filter, and refreshes in the background via WorkManager. |

---

## Key Capabilities & Technical Architecture

- **Tech Stack:** Kotlin, Jetpack Compose, Material 3 (Dynamic Color / Material You + fallback palette), MVVM + Repository pattern, Room (SQLite with migrations v1 -> v4), Paging 3, WorkManager, Retrofit + OkHttp + Kotlinx Serialization, PDFBox-Android, Chrome Custom Tabs, and AppWidgets (`RemoteViewsService` + `values-v31` system tokens).
- **Zero-Backend Privacy & Security Architecture:**
  - All API credentials are stored locally via `local.properties` (excluded from Git) -> `BuildConfig` -> **Android Keystore (`AES-256-GCM`)** encrypted preferences on first launch.
  - **No API keys, keystores, or personal data are included or shared in this repository.**
- **Data Sources Integrated Behind a Common `JobSource` Interface:**
  - **OpenWebNinja / RapidAPI JSearch** (Google for Jobs index — surfaces LinkedIn, IIMjobs, Foundit, Indeed India, Glassdoor, Cutshort, Shine, Hirist, Apna, and corporate career sites)
  - **Jooble India API** (surfaces Internshala, Foundit, Hirist, Workday, SAP SuccessFactors, Oracle Recruiting, iCIMS, Zoho Recruit, Workable, Greenhouse)
  - **Adzuna India API** (optional user-configured credentials)
  - **Keyless Public ATS & Remote Feeds:** Greenhouse, Lever, Ashby, SmartRecruiters, Remotive, and Himalayas
  - **Pre-loaded 100-Company Recruiter Dataset:** Auto-imported at startup from bundled CSV/XLSX master recruiter data, detecting public ATS slugs (`Swiggy`, `Guidepoint`, plus external boards `Paytm`, `Meesho`, `Zeta`, `CRED`) while flagging custom portals cleanly.
  - **Android Share Target (`ACTION_SEND`):** Share any LinkedIn/WhatsApp post, job URL, or Google Form directly to **Shortlist** to extract Company, Role, Location, and Deadline for saving.
- **Deduplication & Single-Pass Analysis:** Cross-source deduplication preserves every portal apply link on a single card, upgrades partial excerpts when richer descriptions exist, analyzes descriptions once with Gemini Flash, and caches results in Room.

---

## Verified Build & Quality Metrics (`v1.4.0`)

- **Automated Test Suite (`./gradlew testDebugUnitTest`):** **26 unit & Robolectric tests passed, 0 failures, 0 errors, 0 skipped** across 10 test suites (Room DAO & dynamic SQL query builder, experience-range slider parsing, portal source normalization, offline/redacted resume parser, PII redaction, Excel/CSV import, cross-source deduplication, MockWebServer API adapters, Share-to-App & WorkManager sync, and widget size/filter persistence).
- **Static Analysis & Release Build:** `./gradlew lintDebug assembleRelease` passed cleanly with R8 minification, resource shrinking, and v2 APK signature verification (`Shortlist-v1.4.0-release.apk`, `8.2 MB`).

---

## Vibe-Coding Playbook: How I Built This With Google Antigravity

If you have zero coding background and want to build production-grade mobile software using **Google Antigravity**, here is the exact sanitized sequence of prompts and project-management iterations used to go from idea to `v1.4.0`.

> **Security Note:** All API keys have been omitted below (`<YOUR_*_KEY>`). Never paste live keys into public issues, commits, or prompts you share publicly.

<details>
<summary><strong>Click to expand the complete sanitized Prompt Playbook (Phases & Iterations 1–13)</strong></summary>

### Prompt 1 — Product Charter, Constraints, Architecture & Phase Gate
```text
Role and goal: Build a native Android app (installable APK) for an MBA student in India applying off-campus. Gather MBA job openings into one list, match them to my resume or chosen filters, and send me to the original page to apply.
Before writing code, show me an implementation plan and task list and wait for my approval. Then build in phases, testing each phase before starting the next.

Tech stack: Kotlin, Jetpack Compose, Material 3, MVVM + Repository, Room, Paging 3, WorkManager, Retrofit/Ktor, Coroutines & Flow, Gemini Flash API. No backend server; keys stored encrypted on device.
Data sources (official/licensed only — no scraping LinkedIn/Naukri/IIMjobs/Glassdoor, no login automation):
1. JSearch API (Google for Jobs)
2. Adzuna India API
3. Public ATS APIs (Greenhouse, Lever, Ashby, SmartRecruiters)
4. Careers page fallback + "Search on portal" links in Chrome Custom Tabs
5. Android Share Target to extract company, role, location, and deadline from shared posts/links
Also import a 100-company Excel list, analyze jobs once (mark missing info "Not mentioned", never guess), score 0–100 with a one-line reason, strip PII from PDF/DOCX before Gemini (warn on images), support background sync every 6 hours, and finish with tests + signed APK.
```

### Prompt 2 — Product Branding & Adaptive Icon
```text
Give the APK a strong name that suits the app ("Shortlist") and design a crisp, minimal, modern adaptive app icon.
```

### Prompt 3 — Seamless Launch Animation
```text
Add a professional 1-second launch splash screen showing the app name and logo that smoothly zooms into the application.
```

### Prompt 4 — UX Simplification, Pre-Bundled Dataset & Hidden Key Management
```text
1. Refine the Shortlist logo to be minimal and modern.
2. Keep the Home screen focused on Upload Resume and Search Manually—move the Cached Overview card and Settings UI out of sight so credentials and quotas are managed silently in the backend (configured via local.properties before build).
3. Auto-import the 100-company MBA recruiter Excel list on first launch and remove manual spreadsheet import UI.
4. Enhance Material You color styling thoughtfully and export v1.1.
```

### Prompt 5 — Multi-Portal Scope, Multi-Select Filters & Search Speed
```text
Source jobs covering LinkedIn Jobs, Naukri, IIMjobs, Foundit, Indeed India, Instahyre, Wellfound, Cutshort, Internshala, and Glassdoor alongside direct company portals.
Add location search + multi-select, an MBA specialization multi-select dropdown, optimize resume-search responsiveness, remove Settings from the visible UI completely, and configure OpenWebNinja JSearch (<YOUR_JSEARCH_API_KEY>).
```

### Prompt 6 — Session State Reset & Portal Diagnostics
```text
1. Explain transparently what is needed for the listed Indian portals to surface jobs reliably.
2. Reset prior resume/manual filter state cleanly whenever returning to the Home screen so manual search shows all available jobs rather than staying locked to an earlier resume.
```

### Prompt 7 — Adding Jooble India + OpenWebNinja JSearch (`v1.2.0`)
```text
Add OpenWebNinja JSearch (<YOUR_JSEARCH_API_KEY>) and Jooble API (<YOUR_JOOBLE_API_KEY>), expand query breadth across MBA roles, fix remaining issues, polish UI, and export v1.2.
```

### Prompt 8 — Labeled Toolbar Controls & Experience Range Slider
```text
In Job Openings, label action controls visibly as "Filters", "Sort", and "Refresh".
Inside Filters -> Experience, keep "All experience" and "Fresher (0-1 yr)", replace "Experience 1+ Years" with "Experienced" plus a year-range slider, and filter stored jobs dynamically based on the selected years of experience.
```

### Prompt 9 — Ensuring Unified Multi-Source Feed in Resume Mode
```text
Ensure results from all indexed job portals and APIs also appear reliably in Resume matching mode as a culmination of all sources, with direct "Apply on [Portal/Company]" navigation to each listing.
```

### Prompt 10 — Resume Extraction Fidelity, Default "All Regions" & 27 New Portals/ATS (`v1.3.0`)
```text
1. Integrate and normalize coverage for TimesJobs, Shine, Hirist, Apna, Naukri Campus, Freshersworld, HerKey, PlacementIndia, Job Hai, National Career Service, Workday Careers, SAP SuccessFactors, Oracle Recruiting/Taleo, iCIMS, SmartRecruiters, Greenhouse, Lever, Darwinbox, Zoho Recruit, Keka, Workable, Ashby, Jobvite, Recruitee, Teamtailor, BambooHR, and PeopleStrong.
2. Fix Resume Upload extraction so complete Education details, ALL relevant skills (not just a subset), and ALL past roles/internships are captured accurately.
3. Set Preferred Locations to "All Regions" by default while still allowing multi-select before searching. Export v1.3.
```

### Prompt 11 — Punch-Hole Cutout Fix & Resizable Material You Widget (`v1.4.0`)
```text
1. Remove the top drag-handle dash on the Filters sheet so it is never blocked by a phone's punch-hole camera cutout.
2. Build a scalable, resizable Google Material You home screen widget synced with the last active filtered list in the app, featuring a Refresh button and adaptive text/layout scaling across widget sizes. Export v1.4.
```

</details>

---

## Setup & Rebuild Instructions (For Local Builds)

API credentials are **never committed to Git**. To build locally on your machine:

1. **Prerequisites:** JDK 17 and Android SDK (Platform 35, Build-Tools `35.0.0`).
2. **Configure `local.properties` (git-ignored) in project root:**
   ```properties
   sdk.dir=/path/to/android-sdk
   GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>
   JSEARCH_RAPIDAPI_KEY=<YOUR_OPENWEBNINJA_OR_RAPIDAPI_JSEARCH_KEY>
   JOOBLE_API_KEY=<YOUR_JOOBLE_INDIA_API_KEY>
   # Optional:
   ADZUNA_APP_ID=<YOUR_ADZUNA_APP_ID>
   ADZUNA_APP_KEY=<YOUR_ADZUNA_APP_KEY>
   ```
   *(Where to obtain free-tier keys: [Google AI Studio](https://aistudio.google.com/) for Gemini Flash, [OpenWebNinja](https://www.openwebninja.com/) / [RapidAPI JSearch](https://rapidapi.com/), [Jooble API](https://jooble.org/api/about), and [Adzuna Developer](https://developer.adzuna.com/).)*
3. **Run tests & build debug/release APK:**
   ```bash
   ./gradlew testDebugUnitTest lintDebug assembleRelease
   ```
4. **Release Signing:** Configure `keystore.properties` (git-ignored) with your own `.jks` keystore prior to `assembleRelease`. Output is generated at `app/build/outputs/apk/release/Shortlist-v1.4.0-release.apk`.

---

## Honest Scope & Platform Notes

- **Direct API vs. Indexed vs. Portal Link Coverage:** Indian portals such as LinkedIn, Naukri, IIMjobs, TimesJobs, Freshersworld, Instahyre, Wellfound, HerKey, PlacementIndia, Job Hai, and NCS—as well as private enterprise ATS boards like Workday/Darwinbox/Keka/Taleo—do not offer open personal APIs. **Shortlist** aggregates every listing surfaced legally through licensed indexers (**JSearch**, **Jooble India**) and open public ATS endpoints (**Greenhouse**, **Lever**, **Ashby**, **SmartRecruiters**), while providing one-tap Chrome Custom Tab search links across all 37 platforms and **Share-to-App** capture.
- **No Credential Risk:** Zero passwords are requested, zero portals are scraped, and PII redaction runs locally before document text is sent to Gemini Flash.
