*Last updated: 2026-12-29 02:54 (UK)*

# CLAUDE.md — Limitless Portal Design

Primary instructions and context for Claude when working in this repository.

## Project Overview

**Limitless Portal Design** is the product planning, UI design, architecture specification, and roadmap repository for the Limitless Modus Portal — an AI-powered operational transformation SaaS platform. This repo separates product design concerns from both the business programme (`limitless`) and the code implementation (`limitless-portal`).

**Repository:** https://github.com/tumai-programmes/limitless-portal-design
**Organisation:** tumai-programmes (Programme Tier)
**Code repo:** `../limitless-portal/` — [tumai-programmes/limitless-portal](https://github.com/tumai-programmes/limitless-portal) (Go + Vue implementation)
**Programme repo:** `../limitless/` — [tumai-programmes/limitless](https://github.com/tumai-programmes/limitless) (business strategy, methodology, engagements)
**SQL operations:** [tumai-hq/sql-hub/limitless-portal](https://github.com/tumai-hq/sql-hub) (monitoring, diagnostics, reports)
**Live URL:** https://portal.limitlessmodus.com/
**Dev URL:** https://dev-portal.limitlessmodus.com/

## Limitless Portal Triad

The Limitless Modus portal is developed across three dedicated repositories, each with a distinct role:

| Repo | Role | What belongs here |
|------|------|-------------------|
| [`limitless`](https://github.com/tumai-programmes/limitless) | **Programme** — business strategy, methodology, engagements | Greg's operational methodology, partnership terms, market research, brand identity, client engagement materials, commercial service definition |
| **`limitless-portal-design`** (this repo) | **Design** — product design, UI/UX, architecture, style system | Figma references, wizard UI layouts, component specs, design tokens (fonts, colours, spacing), architecture decisions, roadmap |
| [`limitless-portal`](https://github.com/tumai-programmes/limitless-portal) | **Code** — implementation, deployment-ready artefacts | Pure code written primarily by AI (Claude Code); Go backend, Vue frontend, CI/CD, Docker, migrations — minimal manual human touch |

**Boundary rule:** If it is about *what the business does* → `limitless`. If it is about *how the product looks and is planned* → `limitless-portal-design`. If it is *deployable code* → `limitless-portal`.

## Shared Resources

| Resource | Location |
|----------|----------|
| Skills (136) | `../../tumai-hq/skills/` - [tumai-hq/skills](https://github.com/tumai-hq/skills) |
| API Credentials | `~/repos/tumai-hq/.mindatlas/credentials/.env` (local only) |
| Shared Config | `~/repos/tumai-hq/.mindatlas/config/` |
| Domain Config | `./config/domain.yaml` |
| Programme knowledge | `../limitless/` — methodology, architecture, engagements |
| Methodology instruments | `../limitless/methodology/invincibility-blueprint/toolkit/` |
| Legal templates | `../limitless/methodology/invincibility-blueprint/legal/` |
| Portal code | `../limitless-portal/` — Go backend, Vue frontend, migrations, deployment |
| Public website | `../limitless-website/` — Nuxt SSG at limitlessmodus.com |
| Webapp stack reference | `../../tumai-hq/it-hub/technology-stack-webapps/` |
| Frontend layouts | `../../tumai-hq/it-hub/technology-stack-webapps/frontend-layouts/` |
| DevExtreme components | `../../tumai-hq/it-hub/technology-stack-webapps/devextreme-components/` |

## File Locations

| Path | Purpose |
|------|---------|
| `architecture/` | Portal architecture spec, system context, data model, API design, status tracker |
| `architecture/portal-spec.md` | Full architecture specification |
| `architecture/status.md` | Current development status and action plan |
| `architecture/notifications.md` | Email notification design spec (AWS SES, templates, API) |
| `design-tokens/` | **Design system source of truth** — colour palette, typography, spacing, radii, shadows |
| `design-tokens/colours.md` | Brand palette, semantic colours, neutral scale, surfaces & borders |
| `design-tokens/typography.md` | Font family, type scale, font weights |
| `design-tokens/spacing.md` | Spacing scale, layout constants, border radii, box shadows |
| `wizard/` | Wizard UI specifications — per-instrument layout designs |
| `wizard/images/` | Wizard screenshots, architecture diagrams, HMRC reference (66 images) |
| `deliverables/` | Formatted outputs (PDF, DOCX) of wizard specs and plans |
| `working/` | Session notes and progress updates |
| `config/` | Domain configuration |

## Technology Stack (Portal)

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Frontend** | Vue 3 (Composition API) + TypeScript | SPA served as static files by Go backend |
| **UI Components** | DevExtreme (Vue edition) | Wizard/stepper, data grids, form editors, file upload |
| **Backend** | Go (gorilla/mux) | REST API for auth, submissions, uploads, synthesis |
| **Database** | Supabase (managed PostgreSQL) via `pgx` driver | Repository pattern allows swapping providers |
| **File Storage** | AWS S3 | Raw artifact uploads; pre-signed URLs for direct browser upload |
| **Auth** | Microsoft Entra ID (Azure AD) SSO | OAuth2/OIDC; JWT for session management |
| **AI Synthesis** | Anthropic API (Claude) | Transcript + audit data → diagnostic findings |
| **Design** | Figma | Source of truth for visual design |
| **Deployment** | Docker + HAProxy + GitHub Actions | BCL self-hosted infrastructure |

## Wizard UI Specifications

Each audit instrument (01–03) has been designed as a multi-step wizard with DevExtreme component mapping:

| Spec | Instrument | Status |
|------|-----------|--------|
| `wizard/specification.md` | Overall wizard specification | Complete |
| `wizard/01-company-audit-layouts.md` | Company Audit (01) — 11 sections, ~200 questions | Complete, implemented |
| `wizard/02-manager-audit-layouts.md` | Manager Audit (02) — 13 sections with dept routing | Complete, not yet implemented |
| `wizard/03-engineer-mini-audit-layouts.md` | Engineer Mini-Audit (03) — 10 sections with job-type modules | Complete, not yet implemented |

## Boundary Rules

- **"Is it about what the business does — methodology, partnerships, research?"** → `limitless/`
- **"Is it about how the portal looks, works, or is architected?"** → here (`limitless-portal-design/`)
- **"Is it deployable code, migrations, or deploy config?"** → `limitless-portal/`
- **"Is it a SQL query for monitoring or analysis?"** → `sql-hub/limitless-portal/`

## Available Skills

Skills are loaded from `../../tumai-hq/skills/` ([tumai-hq/skills](https://github.com/tumai-hq/skills)):

| Category | Skills |
|----------|--------|
| **Documents** | pdf, pdf-form-filler, docx, pptx, pptx-to-pdf, xlsx, book-to-markdown, ch-accounts-to-markdown, report-to-markdown, note-to-pdf, note-to-word, export-images |
| **Research** | article-reflection, source-digest, linkedin, twitter |
| **Finance** | xero, xero-ap-invoice, rent-invoice, rent-invoice-approve, hmrc, tinytax, assembly-ledger, tumai-management-payroll-close, invoice-pdf, invoice-collect, vat-invoice-request, fportal-prompt, n8n-ap-registry, edgematics-invoice, edgematics-agreement, cleaning-bill-ref, dfs-instalment, healf-vat-invoice, restaurant-bill, revolut-fx-fee, tfl-travel-bill, three-topup-bill |
| **Airtable** | airtable |
| **Atlassian** | jira, atlassian-discovery, atlassian-goals, atlassian-projects |
| **Confluence** | confluence-sync, confluence-scan, confluence-summarise, confluence-publisher, confluence-manager, confluence-pull, confluence-email-scan |
| **Google** | gmail, gcalendar, gdocs, gsheets, gdrive-sync, gworkspace-admin, google-ads, google-analytics, youtube, youtube-notes |
| **SEO** | bing-webmaster |
| **Infrastructure** | cloudflare, statuscake, godaddy, deploy, haproxy, nginx-proxy, network, postgres, proxmox, server, ssl, unifi, vm-decommission, website-deploy, domain-audit, domain-diagnose, mobaxterm-sessions, fleet-audit |
| **GIS** | geojson-inject, gis-geometry, gis-outlier-detect, gis-spatial-tag, gpkg-export, gpkg-inject, csv-inject, postcodes-io |
| **Media** | elevenlabs, audio-check, video-convert, html-to-video, fal-lipsync, voice-to-text, remotion-presentation, youtube-capture |
| **Design** | diagram-generator, figma-design, figma-to-code, frontend-design |
| **Companies House** | companies-house, companies-house-cs-preflight, companies-house-cs-postfiling, companies-house-status |
| **Comms** | email-send |
| **Utilities** | skill-creator, task-creator, sync-workspace, sync-repos, refresh-settings, repo-init, integrate-repo, check-integrations, enrich-twin, session-close, hub-session-close, webapp-creator, submission-reset, snagit, watlas, corpus, mailatlas, vitals, direct, fportal, cityfibre-bitbucket-refresh, mept-fixtures-prep, pc-logs, pc-host-canary |
| **Banking** | barclays-inbox |
| **Booking** | acuity |
| **External** | respond-io-ingest, respond-io-media-capture, web-capture-site, hubspot-academy-extract, talent-works-portal |
| **UK** | uk-vehicles |

## Development Conventions

- Use conventional commit messages (`feat:`, `fix:`, `docs:`, `refactor:`)
- Keep PRs focused and small
- Follow the established directory structure
- No secrets in git — credentials live in `~/repos/tumai-hq/.mindatlas/credentials/`

## Related Repositories

### Brain Tier (tumai-hq)

| Repository | Purpose |
|------------|---------|
| `mind-atlas` | This repo - HEAD, research, MIND Jira planning home |
| `skills` | Shared AI skills (136) |
| `business-hub` | Business operations |
| `family-hub` | Personal/family life management |
| `beauty-hub` | Kseniia's beauty business |
| `marketing-hub` | Marketing operations |
| `learning-hub` | Education and training |
| `it-hub` | IT infrastructure and operations |
| `sql-hub` | Central SQL workspace |
| `integrations-hub` | Vendor layer - per-vendor docs, vault contracts, smoke tests, tested adapters; cut-off register (Jira: INTEG) |

### Product Tier (tumai-products)

| Repository | Purpose |
|------------|---------|
| `engine-core` | Reusable portal foundation (Go + Vue/DevExtreme) |
| `node-agent` | Infrastructure monitoring agent (Go + Vue) |
| `my-first-app` | Sandbox web app (Vue + Go) |
| `buildsmart` | Product (Jira: BSMART) - CityFibre FTTH DepoNet dataset custody + viewer |
| `file-sync` | Product (Jira: FSYNC) |
| `finance-portal` | Product |
| `mail-atlas` | Product |
| `media-capture` | Product |
| `media-forge` | Product (Jira: MFORGE) |
| `web-capture` | Product (Jira: WCAP) |
| `screen-capture` | Product (Jira: SCAP) |
| `codex` | Product (Jira: CODEX) |
| `work-atlas` | Product (Jira: WATLAS) |
| `buildsmart-portal` | Buildsmart portal - DepoNet dataset custody, S3-to-UNAS transfer, viewer (Jira: BSMART) |
| `front-desk` | Front Desk (internal name) - agent-first multi-channel product: one AI agent per business on every channel, people behind the desk who supervise and take over; Oblique Beauty first tenant (Jira: FDESK) |
| `media-studio` | Media Studio - web UI over media-forge jobs: review keyframes and guide steps on a timeline, caption, export guides plus screens for Claude Code; third of the media family (Jira: MSTUDIO) |
| `mail-atlas-desktop` | MailAtlas Desktop - the Windows 11 edition of MailAtlas: the Gmail mirror on the machine with a local Postgres shipped with the Host and the Go engine driven as a CLI child, an on-premises twin and S3 backups behind it, an AI station through Tumai.Harness; .NET, WPF, DevExpress 26.1 (Jira: MATLAS, DEC-013) |
| `device-capture` | Device Capture - stills, clips, live mirror and control from Android and iOS devices and emulators on Windows 11: adb, scrcpy and pymobiledevice3 as pinned child processes, the Host owning adb port 5037, Screen Capture as the filing layer; .NET 9, WPF, DevExpress 26.1 (Jira: DCAP, DEC-001) |
| `diary` | Diary - the booking engine behind the Tumai products: a headless Go service with its own API, events and an embeddable widget; the Kseniia Portal and the practitioner phone app as its admin; Kseniia Brow Art the first tenant; Acuity replaced by a provider switch, acuity mode first and native mode at P4 (Jira: DIARY, DEC-001) |
| `data-atlas` | Data Atlas - the ontology over datasets and their files: a model per workspace laid over Postgres (a datlas schema beside untouched data), facts and an overlay, one filter vocabulary on the Windows app, the web, the API and the CLI, files resolved through the NAS, S3 and Corpus; BuildSmart the first workspace; .NET 9, WPF, DevExpress 26.1 (Jira: DATLAS, DEC-001) |
| `finance-portal-desktop` | Finance Portal Desktop - the Windows 11 desktop part of the Finance Portal, Lite first: a tray app that runs FPORTAL's skills and CLI on Fedor's click, collects invoices from mail through MailAtlas and holds a chat through Assembly's floor; .NET, WPF, DevExpress 26.1 (Jira: FPDESK, DEC-FPORTAL-022) |
| `work-atlas-desktop` | Work Atlas Desktop - the Windows 11 desktop part of Work Atlas, Lite first: a window driven by words (a command bar, presets, a CLI) that reads a project's backlog from Work Atlas, prepares a block's cut through Assembly's floor and lands it in Waves, with the bank of cuts matched against Work Atlas; .NET, WPF, DevExpress 26.1 (Jira: WADESK, WATLAS DEC-034) |
| `question-bank` | Question Bank (internal name) - the web app over packs of questions: a bank, a set drawn for one business, a sitting answered on a phone, a readout, behind accounts; Go, Vue 3, PostgreSQL (Jira: QBANK, DEC-001) |
| `contact-atlas` | Contact Atlas (internal name) - the CRM for service businesses with clients and appointments: a business's contacts at every stage, their conversations, the follow-up and the bookings, for many tenants, with the Kseniia Portal as its prototype; Go, Vue 3, PostgreSQL (Jira: CATLAS, DEC-001) |
| `tumai-stream` | Tumai Stream - the video streaming service behind the Tumai products, on tumai.stream: masters in deep storage on the NAS, chunked adaptive renditions on a hot disk, an origin, our own player and embed, public playback first, then private access by short-lived signed tokens and protection against capture; Go, ffmpeg as a pinned child process (Jira: STREAM, DEC-001) |
| `tumai-tv` | Tumai TV - the viewer's side of Tumai Stream, on tumai.tv: videos, channels, playlists and favourites for a viewer, public and personal zones first; Nuxt on the server, a Go API, PostgreSQL; reads Tumai Stream's catalogue API and plays through its embed (Jira: STREAM, Epic STREAM-37, DEC-003, DEC-004) |
| `content-factory` | Content Factory (internal name) - the Windows 11 desktop app where content of every kind (posts, pictures, video, articles) is planned, made, approved, published and measured, for many brands, with Beauty Blogs Desktop as its prototype; the AI through Assembly's floor; .NET, WPF, DevExpress 26.1 (Jira: CONFAC, DEC-001) |
| `tumai-shop` | Tumai Shop - the engine behind each brand's own shop, a service module on tumai.shop: a tenant's catalogue as data, stock that is one, a number or unlimited, the hold from the moment a checkout opens, the order and its fulfilment; never the storefront or the seller, payment through Money; Go, PostgreSQL (Jira: SHOP, DEC-001) |
| `money` | Money (a working name) - the service module that asks Stripe to collect a payment for a tenant on the tenant's own account, hears what happened and tells the product that asked: a payment request and its states, a tenant's connection as sealed rows, signed events; never holds, moves or receives money; Go, PostgreSQL (Jira: MONEY, DEC-001) |
| `module-template` | Module Template - the module skeleton as a repo, the one source a new service module starts from: a tenant on every row behind two walls, keys by an operator's CLI, idempotency, the audit trail, the outbox with a feed and a signed push, the contract file held to the router, the deploy kit; a kit a module takes a copy of, never deployed; Go, PostgreSQL (Jira: MTEMP, DEC-MIND-007) |

### Programme Tier (tumai-programmes)

| Repository | Purpose |
|------------|---------|
| `kseniia` | Kseniia Brow Art programme |
| `kseniia-website` | Renewed kseniia.co.uk (Nuxt + Tailwind, replacing Tilda) |
| `kseniia-website-design` | Kseniia website design assets |
| `kseniia-academy` | Kseniia Academy programme (strategy + curriculum + content; launch-site brief) - the technique-teaching stream of the Kseniia family (umbrella Jira KBA, KACAD proposed) |
| `kseniia-academy-webapp` | Academy webapp (Nuxt + Go); first increment is the kseniia.academy launch site in `web/` (live 2026-09-22 as a noindex draft) |
| `kseniia-academy-webapp-design` | Academy webapp design assets |
| `kseniia-portal-api` | Kseniia portal API |
| `kseniia-portal-web` | Kseniia portal web frontend |
| `kseniia-portal-design` | Kseniia portal design assets |
| `kseniia-client-web` | Kseniia client-facing web app (lightweight, no DevExtreme) |
| `limitless` | Limitless programme |
| `limitless-portal` | Limitless portal webapp |
| `limitless-portal-design` (this repo) | Limitless portal design assets |
| `limitless-website` | Limitless public website (Nuxt SSG) |
| `stationroadclinic-co-uk` | Station Road Clinic programme |
| `stationroadclinic-co-uk-portal` | Clinic patient portal |
| `tumaifibre` | Tumai Fibre programme + tumaifibre.co.uk website (single-repo monorepo, Jira: TFIBRE) |
| `ftth-acquisition-dd-framework` | Tumai Fibre Scope of Work framework (vendor-neutral, mined from CF/Cheetah portfolio; TFIBRE workstream) |
| `cf-condor-migration` | CityFibre Condor FTTH migration |
| `cf-migration-genoa` | CityFibre Genoa FTTH pre-migration DD |
| `cf-migration-falcon` | CityFibre Falcon FTTH pre-migration DD |
| `cf-migration-osprey` | CityFibre Osprey FTTH pre-migration DD |
| `cf-migration-cougar` | CityFibre Cougar FTTH migration |
| `cf-migration-engine` | CityFibre MigrationEngine programme |
| `cf-migration-reference` | Shared CityFibre migration reference assets |
| `cf-migration-template` | CityFibre migration project template |
| `cf-comarch-reference` | CityFibre Comarch reference assets |
| `cf-me-performance-testing-strategy` | CityFibre MigrationEngine performance testing strategy (Tumai deliverable) |
| `cf-me-test` | ME-TEST online testsuite-driver service for the CityFibre IME migration engine pipeline |
| `cf-test-wrapper` | TEST-WRAPPER testsuite-driver running CityFibre migration jobs through Purplecube (`-549` / `-deploy549` are version/deploy variants) |
| `cf-ime-validation` | CF IME Validation (Hotspots) programme (Jira: CFIMEV) |
| `ime-hotspots` | IME hotspots analysis |
| `ime-mock` | IME mock service (OpenAPI codegen + HTTP server; `-mx480` is a variant) |
| `depotnet` | Depotnet programme (Jira: BSMART) - legacy DepoNet/VST data rescue |
| `cf-platform-reference` | CityFibre engineering platform reference - GitHub org, CI/CD, EKS/Argo CD GitOps, ECR, Secrets Manager, RDS, SSO, guardrails; shared truth for every Tumai app inside CityFibre (Jira: CFPLAT) |
| `kseniia-portal-app` | Kseniia Portal App - practitioner phone edition of portal.kseniia.co.uk (native Android + iOS, Jira: KPAPP) |
| `kseniia-portal-app-design` | Kseniia Portal App design assets - Figma exports, design notes, source screenshots (Jira: KPAPP) |
| `oblique` | Oblique Beauty programme - AI booking concierge pilot over Phorest for three South Kensington salons, Telegram first then mobile web; catalogue-as-data thesis (Jira: OBLQ) |
| `kseniia-library` | Kseniia content library - L0 captured sources (HITCH 4.0, HITCH 6.0) and L1 bilingual knowledge nodes shared by Kseniia Academy, Kseniia Business and Kseniia Brow Art (KBA DEC-004) |
| `kseniia-business` | Kseniia Business programme - module outline, lesson content, launch-site brief, offer and pricing (Jira: KBA) |
| `kseniia-business-website` | kseniia.business launch site - Nuxt 4 static + Tailwind, Docker on bcl-website-10 (Jira: KBA) |
| `tumai-fintech` | Tumai Fintech HEAD repo - the fintech venture on the core: research in programme/, the lab of market-data API and MCP probes in lab/; wealth management and brokerage firms; Tumai Capital Ltd as wrapper (Jira: TUMFIN) |
| `tumaicapital-com` | tumaicapital.com - the Tumai Fintech service website on Tumai Capital Ltd: Nuxt 4 static in website/, Docker on bcl-website-10 (Jira: TUMFIN, DEC-002) |
| `kseniia-portal-desktop` | Kseniia Portal Desktop - the Windows 11 edition of the practitioner portal: WPF, DevExpress 26.1, Assembly's floor (the dock, documents and panes, named layouts) over the Go api as the only data path; two layers Core and Windows, no Host until the station; sign-in by the six-digit code through the api (Jira: KPDESK, KPORTAL DEC-033) |
| `kseniia-academy-app` | Kseniia Academy App - native iOS and Android phone app for enrolled Academy students: sign-in, My courses, catalogue, lessons with handouts and audio; iPhone first (Jira: KACMOB, KAC DEC-003) |
| `kseniia-academy-app-design` | Kseniia Academy App design assets - Figma exports, design notes, source screenshots (Jira: KACMOB) |
| `beauty-blogs` | Beauty Blogs HEAD repo - the centre of the network of independent local and themed beauty guides (publisher Qoobo Media Group Ltd), apart from the Kseniia family: the naming rule and tiers, the domain records, the editorial and directory rules, the feed's sources and weekly intake, the template's record and the content contract; the sites release from tumai-websites (Jira: BEAUBLOGS, DEC-001) |
| `beauty-blogs-desktop` | Beauty Blogs Desktop - the back office of the Beauty Blogs network as a Windows 11 app on Assembly's layering (Core, Host, Windows, CLI): the blogs at the portfolio level, a workspace a blog, a post's life from idea to readings, the AI through Assembly's floor; .NET, WPF, DevExpress 26.1 (Jira: BEAUDESK, BEAUBLOGS DEC-003) |
| `beauty-blogs-editorial` | Beauty Blogs editorial record - the working words of every blog (ideas, leads, briefs, drafts, readers' findings), a folder a blog, written by the Beauty Blogs Desktop Host; main takes its pushes, no code, never published (Jira: BEAUDESK, BEAUBLOGS DEC-003) |
| `qoobo-media` | Qoobo Media - the publisher's management repo: the group's brief, the brand across its publications, one note a publication, examples from the field (Future plc the first), the business model as a study; no code, no site (Jira: QMEDIA, DEC-001) |

### Integrations Tier (tumai-integrations)

Runnable integration workloads - `<vendor>-sandbox` prototypes per vendor and `<vendor>-hub` / `<vendor>-gateway` shared services (org created 2026-08-31, DEC-INTEG-006, registered MIND-100). Boundary rule (DEC-INTEG-006, extends DEC-INTEG-004): vendor knowledge, vault contracts, adapters and smoke tests stay in `tumai-hq/integrations-hub`; runnable prototypes and shared gateway services live in `tumai-integrations`; a prototype graduating into a product moves to `tumai-products` deliberately, never by drift. Naming (vendor-first, decided 2026-09-01, DEC-INTEG-006 amendment): `<vendor>-<role>[-<qualifier>]` - `<vendor>` = the integrations-hub slug; `<role>` = `sandbox` (may rot and be archived; topic `sandbox`), `tenant` (registration/config repo a platform reads), `hub` / `gateway` (production treatment). First repo: `telegram-hub` (INTEG-38); next: `argo-cd-sandbox`, `argo-cd-tenant`, `argo-cd-sandbox-espresso` (Tumai twin platform).

| Repository | Purpose |
|------------|---------|
| `telegram-hub` | Telegram bot-host - multi-bot registry, plugin handlers, admin UI; long-poll v1 (Jira: INTEG, Epic INTEG-36) |
| `argo-cd-sandbox` | Tumai twin platform - Argo CD, ApplicationSet, Gateway API, ESO, admission policy, kind config (Jira: INTEG-43) |
| `argo-cd-tenant` | Tumai twin platform - Argo CD registrations apps/<app>/<env>/<tenant>/config.yaml (Jira: INTEG-43) |
| `argo-cd-sandbox-espresso` | Tumai twin platform - espresso sample app, our copy of CityFibre's cf-k8s-espresso-deployment shape (Jira: INTEG-43) |
| `apex-fintech-sandbox` | Apex Fintech Solutions sandbox - the ADK wired into Claude Code and SDK proofs of concept against the AscendOS sandbox for the Tumai Fintech venture; may rot and be archived (Jira: TUMFIN; vendor on INTEG apex-fintech) |
| `drivewealth-sandbox` | DriveWealth sandbox - a UAT replica built from the mirrored OpenAPI definitions, a thin client, proofs of concept and our own MCP server for the Tumai Fintech venture; may rot and be archived (Jira: TUMFIN E7; vendor on INTEG drivewealth) |

### Tumai CF Platform (tumai-cf-platform)

The Tumai CF platform - a one-to-one replica of CityFibre's engineering platform org (`cityfibre-enterprise-architects`) on Tumai's side, built to rehearse and deliver IME-HOTSPOTS and later Tumai apps for CityFibre with full visibility (org created 2026-09-07, CFPLAT DEC-004, registered MIND-105; Jira: CFPLAT, epic CFPLAT-8; plan `cf-platform-reference/platform/tumai-cf-platform/README.md`). The org policy mirrors CityFibre's (Actions allow-list, read-only workflow token, owner-only repo creation, the same org secret `CICD_PRIVATE_KEY` and variable `CICD_APP_ID`). Naming: CityFibre's exact repo names, not the vendor-first INTEG convention - `ime-hotspots` and `cf-k8s-espresso-deployment` (app deployment repos), `tumai-eks-tenant` (Argo CD registrations, tenant `tumai`), `platform` (IaC, add-ons, runbook, journal). Nothing on screen says twin, sandbox or mirror. The reusable installer kit stays in `tumai-integrations/argo-cd-sandbox` (INTEG-43).

| Repository | Purpose |
|------------|---------|
| `tumai-eks-tenant` | Argo CD registrations for the Tumai CF platform - apps/<app>/<env>/tumai/config.yaml, CityFibre's cf-enterprise-architects-eks-tenant shape (Jira: CFPLAT) |
| `cf-k8s-espresso-deployment` | Espresso sample app for the Tumai CF platform - Go service, Dockerfile, kustomize base and overlays, rendered-branch workflows; the shape of CityFibre's cf-k8s-espresso-deployment (Jira: CFPLAT) |
| `platform` | The Tumai CF platform itself - Argo CD project + ApplicationSet over tumai-eks-tenant, gateway, External Secrets, admission policy, namespace limits, cluster IaC, runbook and journal; the platform-team side CityFibre does not show us (Jira: CFPLAT) |
| `me-runner` | ME-RUNNER (Migration Engine Runner) deployment repo on the Tumai CF platform - the primary line of ME-TEST for CityFibre's Kubernetes platform: code, Dockerfile, kustomize base/overlays, rendered-branch workflows; rehearsal of cityfibre-enterprise-architects/me-runner (Jira: CFPLAT E8, app side CFMEPT Track T) |

### Platform Tier (tumai-platform)

Build-and-run engineering - our own development tooling, Kubernetes platforms, AWS infrastructure, scaling, CI and fleet tooling: production-and-maintenance tools, not deliverables (org created 2026-09-26, Team plan; charter ASM DEC-001; Jira: ASM). The long-lasting platform domain; `tumai-cf-platform` is one client-specific direction inside it. Repo types `tool` (internal engineering tools) and `infra` (platform and infrastructure repos). Nothing here is model-specific: tools that drive an AI coding harness spawn the genuine CLI and stay on the Max subscription, never the API.

| Repository | Purpose |
|------------|---------|
| `assembly` | Assembly - the Windows desktop app where coding sessions are produced at scale: many sessions across the orgs started, watched, messaged and closed from one place; drives the genuine Claude Code CLI over stream-json, subscription never API; .NET 9, WPF, DevExpress 26.1 (Jira: ASM) |
| `assembly-mobile` | Assembly Mobile - the phone edition of Assembly: the floor read from a phone over the twin the Host feeds, Android first (Kotlin, Compose), iOS later; model-neutral (Jira: ASM, Epic ASM-249) |
| `corpus` | Corpus - the Windows desktop app that knows every file across every source: one catalog over local disks, shares, the NAS and the clouds, verified moves, viewers and an AI station on a selection through the harness kit; FSYNC retired into it (Jira: CORP) |
| `store-release` | Store Release - the build, sign and upload pipeline for every Tumai mobile app to Google Play and the Apple App Store under the Tumai Management Ltd publisher; account settings stay on INTEG, app listings on each app's key (Jira: STREL) |
| `corpus-mobile` | Corpus Mobile - the phone edition of Corpus: the jobs the Host runs in phase 1, the sources in phase 2, never a folder or a file, over Corpus Relay the Host feeds; Android first (Kotlin, Compose), iOS later; CORPAPP when it has its own cadence (Jira: CORP, DEC-008) |
| `vitals` | Vitals - the Windows desktop app that watches and keeps workstation health through long runs: kernel pools and pool tags, the token count and its rate, process churn by parent, the WSL VM, a local history, alerts and guarded actions on Fedor's word; never spawns a process to take a sample; .NET 9, WPF, DevExpress 26.1 (Jira: VITALS, DEC-001) |
| `tumai-direct` | Tumai Direct - the install, update and removal channel for the Tumai Windows estate: the catalogue of our own desktop apps, CLIs, services and pinned binaries on every machine, GitHub Releases as the feed and never a build, installs on Fedor's word, winget last; the Windows sibling of Store Release; .NET 9, WPF, DevExpress 26.1 (Jira: DIRECT, DEC-001) |
| `waves` | Waves - the app that shows and conducts grouped Assembly runs: an independent Host, a window, Wave Lite, the CLI waves and Waves Relay, with the schema of a wave's record; .NET 9, WPF, DevExpress 26.1; the run record itself is waves-management; planning in mind-atlas/jira/WAVE (Jira: WAVE, DEC-004) |
| `waves-mobile` | Wave Mobile - the phone edition of Waves: the waves, a wave's board, the Timeline, the Inbox, the Log, Cut blocks and the Host's standing with notifications, over Waves Relay the Host feeds; Android first (Kotlin, Compose), iOS later (Jira: WAVE, DEC-005) |
| `waves-management` | Waves Management - the run record of waves: one folder per wave with its manifest, state and logs, the cut checklist and the templates; main takes the seat's push at every step, no code; the app is waves; planning in mind-atlas/jira/WAVEMGMT (Jira: WAVEMGMT, DEC-001) |
| `muster` | Muster - the roll call of a workstation's environment: every repo's Git standing (what lives only on this machine), a baseline per machine role checked against the machine, Leave and Arrive between two machines; a tray app and the CLI muster, reads by default and never commits; .NET 9, WPF, DevExpress 26.1 (Jira: MUSTER, DEC-001) |

### Websites Tier (tumai-websites)

Standalone web presences - one repo per site, a static Nuxt 4 site served from `bcl-website-10` behind `bcl-haproxy-20` with its own certificate under Cloudflare Full (strict) (org created 2026-11-07 00:02 UK on the Team plan, one seat; registered MIND-153). A site that is part of a programme's product stays with its programme (Kseniia, Limitless, TUMFIN). Repo type `website`, named `<domain-with-dashes>-website`; one Jira key per site. First repos: the three sites of MIND-151 (`anaba-nl-website`, `stationroadclinic-co-uk-website` and `vasilyev-co-uk-website`, the last two transferred from tumai-programmes). The sites of the Beauty Blogs network (`beautyinbucks-co-uk-website`, `beautyinberkshire-co-uk-website`) are standalone publications released from the centre BEAUBLOGS (`tumai-programmes/beauty-blogs`) and stay in this tier by decision (BEAUBLOGS DEC-001, point 7).

| Repository | Purpose |
|------------|---------|
| `stationroadclinic-co-uk-website` | stationroadclinic.co.uk - Station Road Clinic public website, transferred from tumai-programmes 2026-11-07 (Jira: SRCUK) |
| `vasilyev-co-uk-website` | vasilyev.co.uk website, transferred from tumai-programmes 2026-11-07 (Jira: VASUK) |
| `fedor-cloud-website` | fedor.cloud - a one-page holder, static Nuxt on bcl-website-10 (Jira: FEDCLOUD) |
| `fedor-expert-website` | fedor.expert - a one-page holder, static Nuxt on bcl-website-10 (Jira: FEDEXPERT) |
| `tumai-cloud-website` | tumai.cloud - a one-page holder, static Nuxt on bcl-website-10 (Jira: TUMCLOUD) |
| `beautyinberkshire-co-uk-website` | beautyinberkshire.co.uk - Beauty in Berkshire, the second guide of the Beauty Blogs network, made from the pilot's template: a live noindex holder until its first release, static Nuxt on bcl-website-10 (Jira: BEAUBERKS; centre BEAUBLOGS) |
| `beautyinbucks-co-uk-website` | beautyinbucks.co.uk - Beauty in Bucks, the pilot guide of the Beauty Blogs network: a live noindex holder until its first release (a magazine with a directory), static Nuxt on bcl-website-10 (Jira: BEAUBUCKS; centre BEAUBLOGS) |
| `credo-group-co-uk-website` | credo-group.co.uk - a one-page holder, static Nuxt on bcl-website-10 (Jira: CREDOUK) |
| `engecosystems-com-website` | engecosystems.com - a one-page holder, static Nuxt on bcl-website-10 (Jira: ENGECO) |
| `net15-nl-website` | net15.nl - a one-page holder, static Nuxt on bcl-website-10 (Jira: NET15NL) |
| `anaba-nl-website` | anaba.nl - a one-page holder, static Nuxt on bcl-website-10 (Jira: ANABANL) |
| `tumai-co-uk` | tumai.co.uk - Tumai Management Ltd corporate site, off Tilda: Nuxt static in website/, Docker on bcl-website-10, transferred from tumai-programmes 2026-11-07 (Jira: TUMUK) |
| `tumai-com-hk` | tumai.com.hk - Tumai Procurement Service Asia Limited corporate site, off Tilda: Nuxt 4 static in website/, Docker on bcl-website-10, transferred from tumai-programmes 2026-11-07 (Jira: TUMHK) |
| `qoobo-co-uk` | qoobo.co.uk - a one-page holding site off WordPress: Nuxt 4 static, Docker on bcl-website-10, transferred from tumai-programmes 2026-11-07 (Jira: QOOBOUK) |
| `surefibre-com` | surefibre.com - Coming Soon holding page off WordPress and Tilda, Tilda rescue archive in _source/: Nuxt static, Docker on bcl-website-10, transferred from tumai-programmes 2026-11-07 (Jira: INTEG-116, DEC-INTEG-011) |
| `tumai-dev-website` | tumai.dev - a one-page holder, static Nuxt on bcl-website-10 (Jira: TUMAIDEV) |
| `tumai-online-website` | tumai.online - a one-page holder behind the redirect to tumai.co.uk until Fedor's word, static Nuxt on bcl-website-10 (Jira: TUMONLINE) |
| `all-websites` | The shared repo of the Websites tier, not a site - the register of every site, the holder template with its renderer, shared design and content, runbooks (Jira: WEBSITES, DEC-001) |
| `booksfortraders-co-uk-website` | booksfortraders.co.uk - a one-page holder, static Nuxt on bcl-website-10; the first site of the finance bookshop (Jira: BOOKFIN) |
| `tumai-stream-website` | tumai.stream - a one-page holder, static Nuxt on bcl-website-10; the landing page of Tumai Stream (Jira: TUMSTREAM) |
| `tumai-tv-website` | tumai.tv - a one-page holder until Tumai TV's app replaces it, static Nuxt on bcl-website-10 (Jira: TUMTV) |
| `tumai-shop-website` | tumai.shop - a one-page holder, static Nuxt on bcl-website-10 (Jira: TUMSHOP) |
| `tumai-money-website` | tumai.money - a one-page holder, static Nuxt on bcl-website-10 (Jira: TUMMONEY) |
| `tumai-day-website` | tumai.day - a one-page holder on the zone of Diary, static Nuxt on bcl-website-10 (Jira: TUMDAY) |

### Games Tier (tumai-games)

The games we make, each game's own site, and tooling that games share (org created 2026-12-22 19:30 UTC; charter CGERBIL DEC-001, ratified 2026-12-22; registered MIND-207). Repo types `website` (a game's own site, named `<domain-with-dashes>-website` and built as a site of the Websites tier is: static Nuxt on `bcl-website-10`) and `game` (a game's own code, its stack named by that game's engine DEC). A game's site lives with its game in this org, not in `tumai-websites`. One Jira key per game, the site on the same board under the label `website`. A third repo type, `lab` (guides, notes per tool and practice projects that may never ship), was added by GAMESLAB DEC-001 on 2026-12-23 (registered MIND-208). A fifth, `service` (a backend that every game shares, the account service the first), was added by TUMGAMES DEC-001's Amendment 1, ratified in full on 2026-12-25 (registered MIND-218). A fourth, `programme` (a game programme's management repo: the brief, the characters and story, the brand, the business around the game, one note a platform; no code), was added by CGERBIL DEC-004 on 2026-12-23. First project: CyberGerbil (Jira: CGERBIL), a programme since DEC-004 with the management repo `cybergerbil`, the site `cybergerbil-com-website`, the pilot repo `cybergerbil-pilot` (the game as its design thread makes it, kept as whole snapshots, and the trial on real devices; DEC-004 Amendment 2 of 2026-12-23) and one game repo for every platform, `cybergerbil-game`, made after the engine DEC; second: Games Lab (Jira: GAMESLAB), the repo where the tier learns its tools; third: Tumai Games (Jira: TUMGAMES, charter DEC-001 ratified 2026-12-23), the umbrella of the tier on tumai.games - the site `tumai-games-website` (a one-page holder live since 2026-12-23), one account for every game (its concept is DEC-002), each game keeping its own domain, site and `hello@` address, and since DEC-001's Amendment 1 of 2026-12-23 the tier's management repo `tumai-games` (what the tier knows; no code), and since DEC-002 of 2026-12-25 the account service's repo `tumai-games-account` (type `service`, Go and PostgreSQL, a scaffold only so far); fourth: Cheese Wheel (Jira: CWHEEL, charter DEC-001 ratified 2026-12-23), the tier's second game, under a working name - the pilot repo `cheese-wheel-pilot` (the Unity project, begun by its design thread and built on the workstation in build sessions since 2026-12-24, through Git LFS), with the players' version `cheese-wheel-game` made after an engine DEC. Fifth: Samurai (Jira: SAMURAI, charter DEC-001 ratified 2026-12-23), the tier's third game, under a working name, a programme from its first day - the management repo `samurai` (what the programme knows; the prompt the game starts from in its `_inbox/`) and the pilot repo `samurai-pilot` (the Unity project as its design thread makes it, kept arrival by arrival through Git LFS), with the site made the day a domain is registered and the players' version `samurai-game` made after a brief and a concept and engine DEC. Sixth: Blob Shot (Jira: BLOBSHOT, charter DEC-001 ratified 2026-12-27), the tier's fourth game, a web game on a host of the publisher's zone, `blobshot.tumai.games` (TUMGAMES DEC-001's Amendment 3 of 2026-12-27: a game may live on a host of its own under tumai.games; until then each game kept its own domain) - the pilot repo `blobshot-pilot` (the pack as its design thread made it, moved whole from the Games Lab, with our limits, probe and study) and the site's repo `blobshot-tumai-games-website` (a one-page holder the first hours, the game's site since the launch of 2026-12-27; its build swaps the page's two outside addresses for copies on its own host and never edits the game's file).

| Repository | Purpose |
|------------|---------|
| `cybergerbil-com-website` | cybergerbil.com - the site of the game CyberGerbil: the designed landing live since 2026-12-22, static Nuxt on bcl-website-10 (Jira: CGERBIL) |
| `games-lab` | Games Lab - where the Games tier learns its tools by doing: guides, notes per tool and practice projects that may never ship; Blender, Unity and Unity Hub first; no game is made here (Jira: GAMESLAB, DEC-001) |
| `cybergerbil` | CyberGerbil - the programme's management repo: the game's brief, the characters and story, the brand, the merchandising and store business, one note a platform; no code (Jira: CGERBIL, DEC-004) |
| `tumai-games-website` | tumai.games - Tumai Games, the umbrella site of the Games tier: a one-page holder until the designed site replaces it, static Nuxt on bcl-website-10 (Jira: TUMGAMES) |
| `cybergerbil-pilot` | CyberGerbil pilot - the game as its design thread makes it, kept as whole snapshots (one web page: plain JavaScript and three.js), and the trial of running it on real devices; not the players' version (Jira: CGERBIL, label pilot, DEC-004 Amendment 2) |
| `cheese-wheel-pilot` | Cheese Wheel pilot - a Unity project (a mouse on a wheel of cheese: a climb up a tower, growing to six modes behind a Game Modes menu), begun by a design thread and built on the workstation in build sessions since 2026-12-24, through Git LFS; not the players' version (Jira: CWHEEL, label pilot, DEC-001 Amendment 1, DEC-002) |
| `tumai-games` | Tumai Games - the Games tier's management repo: the publisher's brand, the list of games, the rules for players, the account's brief, the stores' shared side, the umbrella site's brief; no code (Jira: TUMGAMES, DEC-001 Amendment 1) |
| `samurai` | Samurai (a working name) - the programme's management repo: the game's brief, the characters and story, the brand, the business around the game, one note a platform; no code (Jira: SAMURAI, DEC-001) |
| `samurai-pilot` | Samurai pilot - the game as its design thread makes it: a Unity project (an open-world samurai RPG, part 1 the characters), kept arrival by arrival through Git LFS; not the players' version (Jira: SAMURAI, label pilot, DEC-001) |
| `cybergerbil-game` | CyberGerbil - the game, the players' version for every platform: a release of the game taken whole from the pilot repo, our platform layer around it and one shell a platform, iPhone first; the game's own file is never edited by hand (Jira: CGERBIL, DEC-007) |
| `tumai-games-account` | Tumai Games account - the one account for every game: sign-in by an email code on its own pages, deletion, saved progress and what a player owns; everything keyed by a player and nothing else; Go, PostgreSQL (Jira: TUMGAMES, DEC-002) |
| `blobshot-pilot` | Blob Shot pilot - the game as its design thread makes it: one web page (plain JavaScript and three.js), a cartoon first-person shooter against bots, kept arrival by arrival with our reading of it (limits, probe, study); not the players' version (Jira: BLOBSHOT, label pilot, DEC-001) |
| `blobshot-tumai-games-website` | blobshot.tumai.games - the site of the game Blob Shot on its host of tumai.games: the front page and the game at /play/, live since 2026-12-27, static Nuxt on bcl-website-10 (Jira: BLOBSHOT) |

### Legacy (pre-Claude Code workflow)

- `FedorVasilyev/cheetah-document-analysis` (local folder `repos/fedorgithub/`; the account was named `fedorgithub` until 2026-12-26, MIND-220) - Cheetah FTTH programme. Migration to `tumai-programmes` pending; delivery takes priority.
- `FedorVasilyev/cf-cheetah-migration-sql` (local folder `repos/fedorgithub/`) - already a separate repo.
- `qoobo`, `tumaicoding` - to be reviewed over time.

> **Note:** `web-portal` and `frontend-shared` have been retired. See `it-hub` for frontend patterns and component references.

---

*Created 2026-03-05. Part of the [tumai-programmes](https://github.com/tumai-programmes) ecosystem.*
