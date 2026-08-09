# Inventaire des projets — Bassirou DIOP

> Généré le **9 août 2026** à partir de l'API GitHub des comptes `gsquadsuptech` et `diopbass`
> (66 dépôts balayés : personnels, collaborations et organisations `algorixsolutions` / `ALGORIX-SOLUTIONS`),
> puis annoté et validé manuellement.

## Méthode de comptage

Les commits sont attribués à partir de l'**identité Git de l'auteur**, pas du compte GitHub, car une
partie de l'historique a été signée avec des identités non rattachées.

| Identités considérées comme miennes | Identités exclues |
|---|---|
| `gsquadsuptech`, `gsquadsutech` *(typo)*, `Bassirou DIOP`, `Bassirou Diop`, `diopbass`, `G-squad` | `Algorix Solutions`, `algorixsolutions`, `DrEPL`, `AmadouDeh`, `Lauriane`, `Rougui224`, `Imamsaid`, `MamadouSaidou-hub`, `papakandji`, bots |

L'ancienne adresse `diopbasse32@gamil.com` (faute de frappe sur `gmail`) n'est rattachée à aucun
compte GitHub : ces commits sont comptés ici, mais n'apparaissent pas dans les graphes de
contribution GitHub et ne sont pas récupérables sans réécriture d'historique.

⚠️ **Le nombre de commits ne mesure pas le rôle.** Sur plusieurs projets j'interviens en
**infrastructure / DevOps** (CI/CD, Docker, déploiement, administration serveur) ou en **lead technique**,
activités qui laissent peu ou pas de commits applicatifs. La colonne **Rôle** prime sur la colonne
commits. Certains projets sur lesquels j'ai été développeur senior sont par ailleurs hébergés hors
GitHub (GitLab) et n'apparaissent donc pas dans ce comptage.

---

## Projets principaux

| # | Projet | Rôle | Mes commits | Total | Part | Stack |
|---|--------|------|------------:|------:|-----:|-------|
| 1 | **ALGORIX-SOLUTIONS/edupro-saas-2** | Développeur principal | **1 060** | 1 505 | 70 % | Next.js 16 · React 18 · TypeScript · Prisma 6 + PostgreSQL · Supabase · BullMQ/Redis · Tailwind · Radix UI · Zustand · Zod · Sentry |
| 2 | **gsquadsuptech/ahloulquran** | Développeur | **298** | 885 | 34 % | Next.js 15 · NextAuth · Prisma · Supabase · Redis · BullMQ · Sentry · PL/pgSQL (335 Ko) |
| 3 | **MamadouSaidou-hub/Educonnect_plateforme** | Développeur | **212** | 341 | 62 % | Monorepo pnpm (6 apps) · React + Vite + shadcn · FastAPI + SQLAlchemy + Alembic + PostgreSQL + Redis · chatbot LiteLLM multi-LLM · recommender PyTorch · scraper · Docker + GitHub Actions |
| 4 | **algorixsolutions/smartimport** | Développeur principal | **185** | 243 | 76 % | Next.js 15 · Prisma · Supabase · NextAuth · TanStack Query · Zustand · PL/pgSQL |
| 5 | **algorixsolutions/parkzone** | Développeur | **168** | 491 | 34 % | Monorepo Turborepo/pnpm · NestJS (Prisma, WebSockets, JWT/Passport, Swagger/Scalar, S3, Gemini) · Next.js + next-intl (Leaflet, QR) · prediction-service Python · app *agent* |
| 6 | **gsquadsuptech/edupro_site_vitrine** | Développeur principal | **144** | 149 | 97 % | Next.js 15 · Supabase · Tailwind · Radix · Docker |
| 7 | **diopbass/afriai-academy** *(LMS)* | Développeur unique | **101** | 101 | 100 % | Next.js 15 · React 19 · Prisma 6 · Tailwind v4 · TypeScript 5.7 · Docker Compose · openspec |
| 8 | **Fopica** — `fopica-website` · `fopica-cms` · `fopica-evalcinoche` | Développeur | **29** | 89 | 33 % | Next.js 15 · React 19 · Tailwind v4 · **Strapi 5** (CMS, PostgreSQL, S3) · Docker |
| 9 | **algorixsolutions/algonot** *(SaaS notaires OHADA)* | Développeur contributeur | **20** | 197 | 10 % | Next.js 14 · Prisma · Supabase · BullMQ · TanStack Query |
| 10 | **gsquadsuptech/myRahmah** | Développeur unique | **19** | 19 | 100 % | Flutter / Dart · Firebase (Firestore, Auth) · Supabase SQL |
| 11 | **diopbass/agrofusion-market** + `agro-fusion-api` | Développeur unique | **17** | 17 | 100 % | TypeScript full-stack |
| 12 | **diopbass/suxalikaolack-plugin** | Développeur unique | **14** | 14 | 100 % | Next.js / TypeScript + plugin PHP (WordPress) — ⚠️ *projet abandonné, non abouti* |
| 13 | **algorixsolutions/evaltechafrica** | Développeur principal | **11** | 14 | 79 % | Next.js 15 · next-intl · React 19 · Docker |

---

## Rôle infrastructure / DevOps

Projets où je n'interviens **pas sur le développement applicatif** mais sur le déploiement,
la CI/CD, Docker et l'administration.

| Projet | Rôle | Mes commits | Stack |
|--------|------|------------:|-------|
| **gsquadsuptech/edupro-lead-intel** | Infra — CI/CD, Docker, déploiement, administration | 4 | Python · SQLAlchemy 2 · Playwright + BeautifulSoup · Anthropic + Google GenAI · gspread · Docker |
| **algorixsolutions/algorix-social-agent** | Infra — CI/CD, Docker, déploiement, administration | 3 | Monorepo pnpm/Turborepo · FastAPI + Alembic + uv · Next.js · workers · Jinja |
| **algorixsolutions/yaaycare-platform** | Infra — CI/CD, Docker, déploiement, administration | 3 | Backend + mobile + dashboards nurse/régional + web |

---

## Rôle lead technique

| Projet | Rôle | Mes commits | Stack |
|--------|------|------------:|-------|
| **MamadouSaidou-hub/recrutement-plateformes** | Lead dev et contributeur *(pas développeur principal)* | 7 | Next.js 14 · Supabase · @anthropic-ai/sdk · Zod |
| **1000pourunvie** *(alias 1000pourunecause)* | **Développeur senior** — dépôt principal sur **GitLab**, non comptabilisé ici | — | Laravel *(le dépôt GitHub `gsquadsuptech/1000pourunecause` n'est qu'un résidu, 4 commits hors de moi)* |

---

## Projets secondaires et legacy

| Projet | Rôle | Mes commits | Stack |
|--------|------|------------:|-------|
| **gsquadsuptech/maziza** | Migration + correction de bugs | 6 | Laravel 5.7 · Blade · Vue *(import prod `web-prod`)* |
| **gsquadsuptech/raja** | Migration + correction de bugs | 3 | Laravel · Blade · Vue |
| **gsquadsuptech/prologistics** | Migration + correction de bugs | 1 | Laravel 5.7 · Blade · Vue *(fork du même codebase que maziza)* |
| **diopbass/kans_africa** | Repris à partir de la 2ᵉ version, jamais déployée | 4 | Laravel 8 · Sanctum · JWT (tymon) · L5-Swagger · InfyOm Generator · Yajra DataTables · AdminLTE |
| **diopbass/secugen_api** + `secugen_test` | Développeur | perso | PHP/Laravel + JS — biométrie **SecuGen** (empreintes) |
| **gsquadsuptech/api_model_edupro_ai** | Développeur | 5 | Python — API modèle IA (Procfile / Heroku) |
| **gsquadsuptech/smartpost-backend** + `-front` | Développeur | 1 | Express + TypeORM (TS) · front Flutter/JS |

---

## Dépôts sans contribution de ma part

Listés pour transparence — je n'y ai aucun commit significatif :

| Dépôt | Auteurs réels |
|---|---|
| `gsquadsuptech/ads_proc` | AmadouDeh (74), Mouhamed NDIAYE (4) — 1 commit de moi |
| `SaidouJalloh/afriAi-solutions` | Rougui224 (73), Imamsaid (17) — 0 commit de moi |
| `algorixsolutions/smartboutique_backend` | non mesurable *(dépôt inaccessible via l'API)* |

---

## Synthèse des stacks

**Cœur de métier — Next.js + Prisma + PostgreSQL + Supabase**
Signature commune des 6 plus gros projets : edupro-saas-2, ahloulquran, smartimport, edupro_site_vitrine,
afriai-academy, algonot. Versions Next.js 14 → 16, React 18/19, Tailwind v3 et v4, Radix/shadcn,
Zustand, Zod, TanStack Query.

**Backend polyglotte**
- **NestJS** — parkzone (Prisma, WebSockets, JWT/Passport, Swagger)
- **FastAPI / SQLAlchemy / Alembic** — Educonnect, algorix-social-agent
- **Express + TypeORM** — smartpost-backend
- **Laravel 5.7 → 8** — 1000pourunvie, maziza, prologistics, raja, kans_africa, secugen_api

**Données**
Prisma 6 dominant, PostgreSQL partout, Supabase pour auth + DB, beaucoup de **PL/pgSQL écrit à la main**
(335 Ko sur ahloulquran), SQLAlchemy côté Python.

**Infrastructure & DevOps** *(rôle à part entière sur plusieurs projets)*
Docker & Docker Compose (dev/prod) · CI/CD GitHub Actions · administration serveur · DigitalOcean ·
Sentry · BullMQ + Redis · Turborepo + pnpm workspaces

**CMS**
Strapi 5 (Fopica) · plugin WordPress custom (suxalikaolack)

**IA appliquée**
LiteLLM (multi-LLM) · Google Gemini / GenAI · Anthropic SDK · PyTorch (recommender Educonnect) ·
scraping Playwright + BeautifulSoup

**Mobile**
Flutter + Firebase — myRahmah (100 % perso), smart-boutique

---


## Sites en production

Liens vérifiés le **9 août 2026** (statut HTTP + titre de page confirmés).
Pas de lien GitHub/GitLab : ce sont les URLs publiques exploitables en portfolio.

**15 captures d'écran** générées le 9 août 2026 en **1440 × 900** (viewport, PNG), disponibles dans
`C:\Users\diopb\dev\captures\`.

### Projets principaux

| Projet | Site en ligne | Ce qu'on y voit | Capture |
|--------|---------------|-----------------|---------|
| **EduPro** *(edupro-saas-2)* | https://app.edupro.africa | Application SaaS — écran d'authentification *(recette : `staging.edupro.africa`)* | `captures/edupro-app.png` |
| **EduPro — site vitrine** | https://edupro.africa | Site public de la plateforme de formation professionnelle | `captures/edupro-vitrine.png` |
| **Ahloul Quran** | https://ahloulquran.com | Plateforme de sciences coraniques en ligne | `captures/ahloulquran.png` |
| **ParkZone** *(3 interfaces)* | https://parkzone.sn<br>https://dashboard.parkzone.sn<br>https://agent.parkzone.sn | Site public « Stationnez sans stress » · dashboard admin smart parking · app agent de contrôle terrain | `captures/parkzone-onboarding.png`<br>`captures/parkzone-public.png`<br>`captures/parkzone-dashboard.png`<br>`captures/parkzone-agent.png` |
| **Smart Import** | https://smartimport.algorixsolutions.com | « Votre activité d'importation, enfin sous contrôle » | `captures/smartimport.png` |
| **EduConnect Afrika** | https://app.educonnectafrika.com | Plateforme d'orientation étudiante en Afrique | `captures/educonnect.png` |
| **FOPICA** | https://fopica.sn | Site du Fonds de Promotion de l'Industrie Cinématographique et Audiovisuelle du Sénégal | `captures/fopica.png` |
| **FOPICA EvalCinoche** | https://espace.fopica.sn | Espace d'évaluation des projets cinématographiques | `captures/fopica-evalcinoche.png` |
| **EvalTech Africa** | https://evaltechafrica.com | « La donnée au service de l'impact en Afrique » | `captures/evaltechafrica.png` |
| **MyRahmah** | https://myrahmah.ecolerahmah.com | Application web Flutter de l'École Rahmah | `captures/myrahmah.png` |

### Projets legacy encore en production

| Projet | Site en ligne | Ce qu'on y voit | Capture |
|--------|---------------|-----------------|---------|
| **Maziza** | https://maziza.com | Système MAZIZA — écran de connexion (Laravel) | `captures/maziza.png` |
| **Smart Transit** *(prologistics)* | https://prologistics.algorixsolutions.com | SMART TRANSIT — écran de connexion (Laravel) | `captures/smarttransit.png` |

### Contexte employeur / client

| Entité | Site |
|--------|------|
| **Algorix Solutions** | https://algorixsolutions.com |
| **afriAI Solutions** | https://afriaisolutions.com |

### Projets sans URL publique

À illustrer **uniquement par captures d'écran** — pas de site en ligne accessible :

| Projet | Raison |
|--------|--------|
| **AfriAI Academy** *(LMS)* | déployé en interne, pas de domaine public identifié |
| **Algonot** *(SaaS notaires OHADA)* | `app.algonot.com` configuré mais ne répond pas |
| **AgroFusion Market** | pas de déploiement public |
| **Suxali Kaolack** | projet abandonné, jamais mis en ligne |
| **Kans Africa** | 2ᵉ version jamais déployée |
| **Yaay Care** | plateforme interne (backend + mobile + dashboards) |
| **Algorix Social Agent** · **EduPro Lead Intel** | outils internes, pas d'interface publique |
| **SecuGen** *(biométrie)* · **SmartPost** · **API modèle IA** | modules techniques / API, sans front public |
| **1000pourunvie** | Laravel hébergé sur GitLab — URL à fournir |

### Reste de l'inventaire

Dépôts existants mais non retenus comme références (prototypes, hackathons, dépôts tiers,
apprentissage) : `backend_lo` · `plateforme-retrouvemoi` · `belofa_web` / `belofa_api` / `belofa_back` ·
`fundflow` · `yimo-front` / `yimmo-back` · `evalcinoche-mailer` · `smart-boutique` /
`smartboutique_backend` · `Portail_client` · `Gestion_interne_commussion_sirius` · `algonot_web` ·
`hakathon-laravel-vue-back-end` · `laravel-firebase-auth` · `reactjs-firbase-auth` ·
`nextjs-dashboard` · `nmig` · `test-task` · `ads_proc` · `afriAi-solutions`

---


## Configuration Git locale

Deux comptes GitHub, séparés par alias SSH dans `~/.ssh/config` :

| Alias SSH | Clé | Compte | Identité Git |
|---|---|---|---|
| `github.com-work` | `id_ed25519_work` | `gsquadsuptech` | `Bassirou DIOP <gsquadsuptech@gmail.com>` *(global)* |
| `github.com-algorix` | `id_ed25519_algorix` | org `algorixsolutions` | idem global |
| `github.com-personal` | `id_ed25519_personal` | `diopbass` | `Bassirou DIOP <51828280+diopbass@users.noreply.github.com>` *(override local)* |

Dépôts locaux avec override `diopbass` : `afriAI_academy`, `afriAi-solutions`, `educonnect`, `sirius`.
Tous les autres héritent du global.
