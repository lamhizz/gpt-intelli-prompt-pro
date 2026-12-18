# Lens Routing & Sub-Agent Pod Matrix

Use this routing matrix during **Phase 0 (Reconnaissance)** to decide which of
the 51 audit lenses apply to the target repository and how to group them into
parallel specialist pods.

> **Principle:** Activate every lens that genuinely fits the codebase; skip
> lenses whose domain does not exist in the repo (documenting skipped lenses in
> the Executive Dashboard).

---

## 1. Specialist Pod Architecture

Group active lenses into **up to 9 parallel pods** so each sub-agent stays
focused on one coherent reference file and inspects the most relevant part of
the codebase:

| Pod | Role Title | Reference File | Contained Lenses | When to Activate |
| :--- | :--- | :--- | :--- | :--- |
| **Pod 1** | Architecture, Release-Proofing & Tooling Auditor | `references/lenses/core-architecture.md` | `:gsysarchitect`, `:gsysrefactor`, `:gsysfsd`, `:gsyscontext`, `:gsyscompat` (`:gsysreleaseproof`), `:gsystools` (`:gsyspipelines`) | **Always** (universal). Skip `:gsysfsd` on tiny single-file scripts or pure backend CLIs where feature-slicing doesn't fit. |
| **Pod 2** | Security & Quality Auditor | `references/lenses/security-quality.md` | `:gsyssecurity`, `:gsysqa`, `:gsysaitest` | **Always** (universal). |
| **Pod 3** | Product, UX & Visual Auditor | `references/lenses/ux-product-design.md` | `:gsysuxui`, `:gsysvisual`, `:gsysuxflows` (`:gsysjourneys`), `:gsysonboarding` (`:gsysftue`), `:gsysfriction`, `:gsysaccess`, `:gsysmotion`, `:gsysucd` (`:gsysusercentric`) | Any repo with a **user-facing UI** (web app, mobile app, desktop app, browser extension popup/options). Split into **Pod 3A (UX/UCD/Flows/Onboarding/Friction)** and **Pod 3B (Visual/A11y/Motion)** in `deep` mode or large UI repos. |
| **Pod 4** | Web Performance, Growth & Offline Auditor | `references/lenses/web-performance-growth.md` | `:gsysperformance`, `:gsysseo`, `:gsysanalytics`, `:gsysoffline` | Activate per-signal: `:gsysperformance` for any web/client UI; `:gsysseo` for public websites/SSR/SSG/marketing pages; `:gsysanalytics` when telemetry/events or growth funnels exist; `:gsysoffline` for PWAs, mobile apps, local-first apps, or apps using IndexedDB/SQLite/Service Workers. |
| **Pod 5** | Backend, Data & DevOps Auditor | `references/lenses/backend-data-cloud.md` | `:gsysbackend`, `:gsysdata`, `:gsysdevops` | Activate per-signal: `:gsysbackend` if API routes/servers exist; `:gsysdata` if SQL/ORM/NoSQL/schema/migrations exist; `:gsysdevops` if Docker, K8s, Terraform, cloud configs, or deployment pipelines exist. |
| **Pod 6** | Stack & AI Specialist Auditor | `references/lenses/specialized-stacks.md` *(Section A)* | `:gsysredux`, `:gsysfastapi`, `:gsysmonorepo`, `:gsysagent` | Activate **strictly by repo signal** (see Section 2). |
| **Pod 7** | Platform & Compute Specialist Auditor | `references/lenses/specialized-stacks.md` *(Section B)* | `:gsyscapacitor`, `:gsysapple`, `:gsysandroid`, `:gsysextension`, `:gsyswasm`, `:gsyswebgl` (`:gsysfx`), `:gsys-apple-sensors`, `:gsys-apple-intelligence`, `:gsys-apple-surfaces` | Activate **strictly by repo signal** (see Section 2). |
| **Pod 8** | Growth, Monetization & Retention Auditor | `references/lenses/growth-monetization-retention.md` | `:gsysgamify` (`:gsysgame`), `:gsysmonetize` (`:gsysgtm`), `:gsysretain` (`:gsyslifecycle`), `:gsysfeedback` (`:gsysreviews`), `:gsysvip` (`:gsysluxury`), `:gsysshare` (`:gsysreferral`) | Activate per-signal for end-user/consumer/SaaS apps with monetization, retention, sharing, reviews, or VIP positioning. |
| **Pod 9** | Craft, Personalization, Sound & Creative Edge Auditor | `references/lenses/craft-personalization-delight.md` | `:gsyssettings`, `:gsyspersonalize` (`:gsyscustomize`), `:gsyssound` (`:gsysaudio`), `:gsyspolish` (`:gsysdetail`), `:gsysdelight` (`:gsyseaster`), `:gsyswild` (`:gsyscreative`), `:gsysodd` (`:gsysinconsistent`), `:gsysattention` (`:gsysfocus`) | Activate per-signal for user-facing products. Split into **Pod 9A (Settings/Personalization/Attention/Oddities)** and **Pod 9B (Polish/Sound/Delight/Creative)** in `deep` mode if 5+ lenses are active. |

*Note: If a pod has 0 active lenses after signal detection, do NOT spawn that pod. If Pod 6 and Pod 7 only have 1 active lens each, you may combine them into a single Specialist Pod.*

---

## 2. Numbered Interactive Menu & Signal Detection Table

Every lens has a fixed menu number (`[1]`–`[51]`). During **Phase 0.5**, present
the menu using these exact numbers and mark every lens matched by repo signals
with `★`.

### Interactive Menu Template (Present to User in Phase 0.5)

```markdown
### Repo Fingerprint (Quick Recon)
- **Detected:** <app type & primary stack>
- **Output Path:** `ideation/ideas-backlog.md`

### Choose Which Lenses to Run
- **`[0]` AI-Suggested Set ★ (Recommended):** `<comma-separated matched numbers & short names>`
- **`[Q]` Quick 80/20 Scan:** Core 3 pods only (fastest)
- **`[A]` All Applicable (Deep):** Every relevant lens at max depth

**Architecture, Release-Proofing & Tooling (Pod 1):**
`[1]` Architecture (`:gsysarchitect`) | `[2]` Refactor & Tech Debt (`:gsysrefactor`) | `[3]` Feature-Sliced Design (`:gsysfsd`) | `[4]` Agent Context & ADRs (`:gsyscontext`) | `[36]` Update Compatibility & Release-Proofing (`:gsyscompat`) | `[37]` Dev Pipelines, CLI & Utilities (`:gsystools`)

**Security & Quality (Pod 2):**
`[5]` App Security (`:gsyssecurity`) | `[6]` QA & CI/CD (`:gsysqa`) | `[7]` AI-Native TDD Harness (`:gsysaitest`)

**Product, UX & Visual (Pod 3):**
`[8]` UX/UI Cognitive Ergonomics (`:gsysuxui`) | `[9]` Design System & Visual (`:gsysvisual`) | `[10]` User Flows & Journeys (`:gsysuxflows`) | `[11]` Onboarding & FTUE (`:gsysonboarding`) | `[12]` Support & Friction Deflection (`:gsysfriction`) | `[13]` Accessibility / WCAG (`:gsysaccess`) | `[14]` Motion & Spatial UI (`:gsysmotion`) | `[35]` User-Centric Design & Mental Models (`:gsysucd`)

**Web Performance, Growth & Offline (Pod 4):**
`[15]` Core Web Vitals & Perf (`:gsysperformance`) | `[16]` Technical SEO (`:gsysseo`) | `[17]` Telemetry & Analytics (`:gsysanalytics`) | `[18]` Offline-First & Sync (`:gsysoffline`)

**Backend, Data & Cloud (Pod 5):**
`[19]` Backend & API Design (`:gsysbackend`) | `[20]` Database & Queries (`:gsysdata`) | `[21]` Cloud Infra & DevSecOps (`:gsysdevops`)

**Stack & AI Specialists (Pod 6):**
`[22]` Redux Toolkit (`:gsysredux`) | `[23]` FastAPI & Async Python (`:gsysfastapi`) | `[24]` Monorepo / Turborepo (`:gsysmonorepo`) | `[25]` AI Systems, RAG & LLMs (`:gsysagent`)

**Platform & Compute Specialists (Pod 7):**
`[26]` Capacitor Cross-Platform (`:gsyscapacitor`) | `[27]` iOS & App Store (`:gsysapple`) | `[28]` Android & Play Store (`:gsysandroid`) | `[29]` Browser Extension MV3 (`:gsysextension`) | `[30]` WebAssembly (`:gsyswasm`) | `[31]` WebGL & Shaders (`:gsyswebgl`) | `[32]` Apple Sensors, Radio & Audio (`:gsys-apple-sensors`) | `[33]` Apple On-Device AI & Vision (`:gsys-apple-intelligence`) | `[34]` Apple Widgets & OS Surfaces (`:gsys-apple-surfaces`)

**Growth, Monetization & Retention (Pod 8):**
`[38]` Gamification & Loops (`:gsysgamify`) | `[39]` Monetization & GTM (`:gsysmonetize`) | `[40]` Return, Lifecycle & Retention (`:gsysretain`) | `[41]` Feedback & Reviews (`:gsysfeedback`) | `[42]` VIP & Exclusive Experience (`:gsysvip`) | `[43]` Organic Share & Referrals (`:gsysshare`)

**Craft, Personalization, Sound & Creative Edge (Pod 9):**
`[44]` Settings & Preferences (`:gsyssettings`) | `[45]` Personalization & Customization (`:gsyspersonalize`) | `[46]` UI Sound & Audio Ergonomics (`:gsyssound`) | `[47]` Micro-Polish & Detailing (`:gsyspolish`) | `[48]` Easter Eggs & Delights (`:gsysdelight`) | `[49]` Unconventional & Creative (`:gsyswild`) | `[50]` Inconsistencies & Oddities (`:gsysodd`) | `[51]` Attention Management & Focus UX (`:gsysattention`)

> *(Mark matched lenses inline with `★`, e.g., `[8] ★ UX/UI`)*
>
> **Reply with:** `0` (AI-suggested), `Q` (quick), `A` (all applicable), numbers like `1, 8, 15`, or modifiers like `0 + 16 - 14`.
```

### Automatic Signal Detection Table

Check these concrete repository signals during Phase 0:

| # | Lens | Original Trigger | ID Prefixes | Repo Signals That Activate This Lens (`★`) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **AI-Native Architecture** | `:gsysarchitect` | `AIDEV`, `ARCH`, `SCALE`, `GUARD` | Always active. |
| **2** | **Legacy Rescue & Refactor** | `:gsysrefactor` | `DECOUP`, `DCE`, `MIG`, `SAFE` | Always active (especially repos with files >400 LOC, TODOs, mixed patterns, or legacy deps). |
| **3** | **Feature-Sliced Design** | `:gsysfsd` | `FSD`, `TOK`, `BARREL` | Multi-feature frontend or full-stack repos with role-based folders (`components/`, `hooks/`, `utils/`, `services/`). |
| **4** | **Embedded Agent Context** | `:gsyscontext` | `CTX`, `ADR`, `DOC` | Always active (checks `AGENTS.md`, `.cursorrules`, `docs/adr/`, TSDoc/Zod descriptions). |
| **5** | **Application Security** | `:gsyssecurity` | `VULN`, `AUTH`, `CRYPT`, `DEF` | Always active. |
| **6** | **QA & CI/CD Pipelines** | `:gsysqa` | `UNIT`, `E2E`, `CI`, `QA` | Always active. |
| **7** | **AI-Native TDD Harness** | `:gsysaitest` | `TDD`, `PURE`, `HARN` | Always active. |
| **8** | **UX/UI Cognitive Ergonomics** | `:gsysuxui` | `COG`, `INT`, `UI`, `DEL` | Any interactive UI (`src/components`, `.tsx`, `.jsx`, `.vue`, `.svelte`, `.html`, SwiftUI, etc.). |
| **9** | **Design System & Visual** | `:gsysvisual` | `SYS`, `AESTH`, `LAY` | Any UI with CSS/Tailwind/SCSS/styled-components/design tokens. |
| **10** | **User Journeys & Flows** | `:gsysuxflows` / `:gsysjourneys` | `FLOW`, `JRN`, `EDGE` | Multi-screen or multi-step interactive apps (routing, modals, wizards, dashboards). |
| **11** | **Onboarding & FTUE** | `:gsysonboarding` / `:gsysftue` | `CORE`, `WIZ`, `HABIT` | End-user products with signup, first-run setup, dashboards, or empty states. |
| **12** | **Support & Friction Deflection** | `:gsysfriction` | `ERR`, `HELP`, `BUG` | Any user-facing app with forms, error boundaries, toasts, or API error handling. |
| **13** | **Accessibility (a11y)** | `:gsysaccess` | `NAV`, `SR`, `VIS`, `A11Y` | Any user-facing web/mobile/extension UI. |
| **14** | **Motion & Spatial UI** | `:gsysmotion` | `MOT`, `SPAT`, `SENS` | Interactive UIs, especially with `framer-motion`, `gsap`, `reanimated`, CSS animations, or haptics. |
| **15** | **Core Web Vitals & Perf** | `:gsysperformance` | `CWV`, `NET`, `REND`, `RES` | Any web frontend, SPA, SSR app, or browser-rendered UI. |
| **16** | **Technical SEO** | `:gsysseo` | `CRAWL`, `SCHEMA`, `ONPG` | Public-facing websites, blogs, landing pages, Next.js/Astro/Nuxt/Remix/HTML sites. Skip for private internal tools or local-only apps. |
| **17** | **Product Telemetry & Analytics** | `:gsysanalytics` | `TAX`, `PIPE`, `PRIV`, `OBS` | Presence of PostHog, Segment, Mixpanel, GA4, Amplitude, Plausible, or custom event tracking—or growth-oriented SaaS/consumer apps. |
| **18** | **Offline-First & Sync** | `:gsysoffline` | `LOC`, `SYNC`, `SW` | PWAs, Service Workers, IndexedDB/Dexie/RxDB/SQLite/WatermelonDB, Capacitor mobile apps, or local-first apps. |
| **19** | **Backend & API Design** | `:gsysbackend` | `API`, `MID`, `TOPO` | Express, Fastify, NestJS, Hono, Next.js API routes, tRPC, GraphQL, Go/Rust/Python HTTP servers. |
| **20** | **Database & Queries** | `:gsysdata` | `SCHEMA`, `QUERY`, `DBSCALE`, `CACHE` | Prisma, Drizzle, SQLAlchemy, TypeORM, Supabase, SQL migrations, Postgres/MySQL/SQLite/MongoDB/Redis. |
| **21** | **Cloud Infra & DevSecOps** | `:gsysdevops` | `IAC`, `DOCKER`, `DEVSEC`, `FINOPS` | `Dockerfile`, `docker-compose`, Terraform/OpenTofu, K8s/Helm, Vercel/Netlify/Fly/Cloudflare configs, `.github/workflows`. |
| **22** | **Redux Toolkit (RTK)** | `:gsysredux` | `RTKQ`, `MEMO`, `STORE`, `TS` | `@reduxjs/toolkit`, `redux`, `react-redux`, `redux-saga`, or `redux-thunk` in dependencies. |
| **23** | **FastAPI & Async Python** | `:gsysfastapi` | `FAST`, `PYD`, `ASYNC`, `TOOL` | `fastapi`, `pydantic`, `uvicorn`, `starlette`, or `sqlalchemy` in `pyproject.toml`/`requirements.txt`. |
| **24** | **Monorepo Architecture** | `:gsysmonorepo` | `MONO`, `PKG`, `TURBO` | `turbo.json`, `nx.json`, `pnpm-workspace.yaml`, `lerna.json`, or `workspaces` in `package.json`. |
| **25** | **AI Systems, RAG & LLMs** | `:gsysagent` | `RAG`, `PRMPT`, `AGENT`, `LLMOPS` | `openai`, `@google/genai`, `anthropic`, `ai` (Vercel AI SDK), `langchain`, `llamaindex`, vector DBs, or prompt templates. |
| **26** | **Capacitor Cross-Platform** | `:gsyscapacitor` | `CAP`, `MOBUI`, `CAPBLD` | `@capacitor/core`, `capacitor.config.*`, or hybrid web-to-mobile wrapper setup. |
| **27** | **iOS & App Store Readiness** | `:gsysapple` | `IOSUX`, `REJV`, `APL` | `ios/` directory, `Info.plist`, Xcode project, SwiftUI, or Capacitor targeting iOS. |
| **28** | **Android & Play Store** | `:gsysandroid` | `DROID`, `PLAY`, `MD3` | `android/` directory, `AndroidManifest.xml`, Gradle, Kotlin, or Capacitor targeting Android. |
| **29** | **Browser Extension (MV3)** | `:gsysextension` | `MV3`, `MSG`, `DOM`, `EXTSEC` | `manifest.json` with `manifest_version`, `chrome.*` / `browser.*` APIs, content scripts, or background service workers. |
| **30** | **WebAssembly (WASM)** | `:gsyswasm` | `COMP`, `MEM`, `WASMBLD` | `.wasm` files, `wasm-pack`, `wasm-bindgen`, Rust/Zig/C++ compute modules, `SharedArrayBuffer`, or heavy CPU-bound JS loops. |
| **31** | **WebGL, 3D & Shaders** | `:gsyswebgl` / `:gsysfx` | `VFX`, `GPU`, `IX` | `three`, `@react-three/fiber`, `babylonjs`, `pixi.js`, `.glsl`/`.vert`/`.frag` shaders, or WebGL/WebGPU canvas pipelines. |
| **32** | **Apple Sensors, Radio & Audio** | `:gsys-apple-sensors` / `:gsysapplesensors` | `SENS`, `RADIO`, `DSP`, `BRIDGE` | `ios/` or Swift targets using `CoreMotion`, `CoreLocation`, `MapKit`, `NearbyInteraction`, `MultipeerConnectivity`, `CoreBluetooth`, `CoreNFC`, `ARKit`, `RoomPlan`, `CoreHaptics`, `AVAudioEngine`, `CoreMIDI`, `SoundAnalysis`, `ShazamKit`, `LocalAuthentication`, or `HealthKit`. |
| **33** | **Apple On-Device AI & Vision** | `:gsys-apple-intelligence` / `:gsysappleai` | `FM`, `ML`, `VIS`, `NLP` | `ios/` or Apple Swift targets using `FoundationModels`, `CoreML` (`.mlpackage`), `Vision`, `VisionKit`, `Speech`, `NaturalLanguage`, `Translation`, `WritingTools`, or `ImagePlayground`. |
| **34** | **Apple Widgets & OS Surfaces** | `:gsys-apple-surfaces` / `:gsysapplesurfaces` | `WDG`, `LIVE`, `INTENT`, `EXT` | `ios/` or Apple targets with `WidgetKit`, `ActivityKit` (Live Activities / Dynamic Island), `ControlWidget`, `AppIntents`, `CoreSpotlight`, App Groups, Share/Action/Notification Extensions, or App Clips. |
| **35** | **User-Centric Design (UCD)** | `:gsysucd` / `:gsysusercentric` | `UCD`, `IA`, `AGENCY`, `VAL` | Any user-facing product, web/mobile/desktop UI, forms, workflows, or navigation where human mental models, JTBD, user agency, or usability validation apply. |
| **36** | **Update Compatibility & Release-Proofing** | `:gsyscompat` / `:gsysreleaseproof` | `MIGR`, `VERS`, `UPG` | Any app with persisted user state (`localStorage`, IndexedDB, SQLite, DB migrations, config files), versioned APIs, or shipped client releases. |
| **37** | **Dev Pipelines, CLI & Utilities** | `:gsystools` / `:gsyspipelines` | `AUTO`, `UTIL`, `CLI` | Any repo with build/asset/release scripts (`package.json` scripts, Makefile, `scripts/`, CI workflows) or manual dev/QA setup steps. |
| **38** | **Gamification & Progression** | `:gsysgamify` / `:gsysgame` | `PROG`, `LOOP`, `REWD` | Consumer, learning, productivity, habit, fitness, or repeat-action apps where milestones, mastery, quests, or streaks increase engagement. |
| **39** | **Monetization & GTM** | `:gsysmonetize` / `:gsysgtm` | `PAY`, `GTM`, `ENT` | Commercial/SaaS/mobile products with pricing pages, Stripe/StoreKit/RevenueCat/IAP, feature gating, trials, or launch/GTM goals. |
| **40** | **Return, Lifecycle & Retention** | `:gsysretain` / `:gsyslifecycle` | `RET`, `LIFE`, `CHURN` | Multi-session products where repeat usage, session continuity, reminders/notifications, digests, or dormancy reactivation matter. |
| **41** | **Feedback & Reviews** | `:gsysfeedback` / `:gsysreviews` | `REV`, `VOC`, `TRIAGE` | End-user mobile/web/extension products targeting App Store/Play/Chrome Store ratings or continuous in-app user feedback. |
| **42** | **VIP & Exclusive Experience** | `:gsysvip` / `:gsysluxury` | `LUX`, `CONC`, `VIP` | Premium, luxury, executive, prosumer, or high-willingness-to-pay apps aiming for quiet-luxury craftsmanship and concierge discretion. |
| **43** | **Organic Share & Referrals** | `:gsysshare` / `:gsysreferral` | `SHARE`, `VIRAL`, `DIST` | Products creating shareable outputs, summaries, cards, public links, or collaborative/referral growth loops. |
| **44** | **Settings & Preferences** | `:gsyssettings` | `SETIA`, `PREF`, `CONF` | Any app with a Settings/Preferences screen, user configuration store, account options, or data backup/reset controls. |
| **45** | **Personalization & Customization** | `:gsyspersonalize` / `:gsyscustomize` | `CUST`, `ADAPT`, `IDENT` | Interactive apps where themes, density, saved views, pinned shortcuts, workspace presets, or remembered defaults boost ownership. |
| **46** | **UI Sound & Audio Ergonomics** | `:gsyssound` / `:gsysaudio` | `SND`, `AUDIO`, `ERGO` | Tactile mobile/desktop/web apps, games, creative tools, or apps using Web Audio / CoreAudio / haptics where subtle sonic feedback elevates feel. |
| **47** | **Micro-Polish & Detailing** | `:gsyspolish` / `:gsysdetail` | `STATE`, `CRAFT`, `FIN` | Any user-facing UI ready for pre-launch finishing, optical/typography polish, micro-state completeness, and dark/light parity. |
| **48** | **Easter Eggs & Delights** | `:gsysdelight` / `:gsyseaster` | `EGG`, `JOY`, `SOUL` | Consumer or brand-driven products looking for discoverable Easter eggs, milestone warmth, and memorable cult-favorite personality. |
| **49** | **Unconventional & Creative** | `:gsyswild` / `:gsyscreative` | `WILD`, `META`, `INVT` | Product ideation passes seeking bold differentiation, lateral-thinking metaphors, and signature category-breaking mechanics. |
| **50** | **Inconsistencies & Oddities** | `:gsysodd` / `:gsysinconsistent` | `ODD`, `DRIFT`, `QUIRK` | **Always applicable** on multi-screen/multi-module repos to catch copy drift, mismatched interaction patterns, and half-wired states. |
| **51** | **Attention Management & Focus UX** | `:gsysattention` / `:gsysfocus` | `ATTN`, `CALM`, `ZEN` | Any user-facing app with dashboards, notifications, badges, modals, or deep-work/creation workflows needing calm visual hierarchy. |

---

## 3. Mode Budget Guidelines

| Mode | Active Pods | Ideas per Active Lens | Target Total Backlog Size (Post-Dedup) |
| :--- | :--- | :--- | :--- |
| **`quick`** | 3 core pods | 2–4 highest-leverage ideas | ~15–25 ideas |
| **`standard`** | All matched pods (typically 4–6) | 3–5 high-leverage ideas | ~30–55 ideas |
| **`deep`** | All matched pods (split large UI pod into 3A + 3B) | 5–8 ideas | ~55–90 ideas |
| **`focused`** | Only requested pods/lenses | 5–8 ideas per requested lens | ~15–40 ideas |
