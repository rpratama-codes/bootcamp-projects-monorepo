# Bootcamp Projects Monorepo

A **moon**-managed monorepo unifying full-stack web, backend, and mobile projects built during the **Pijarcamp** bootcamp by **Rizqi Pratama** (and Team A Batch 15 for Mama Recipe), preserving each project's complete Git commit history under `apps/`.

## Projects Overview

| Product | App | Stack | Tech Highlights | Docs |
| --- | --- | --- | --- | --- |
| **Mama Recipe x Orenji** | [`apps/recipe_be`](./apps/recipe_be) | Backend | Express.js, Sequelize, PostgreSQL, Firebase Admin (FCM/Firestore), SMTP, Cloudinary | [README](./apps/recipe_be/README.md) |
| **Mama Recipe x Orenji** | [`apps/recipe_fe`](./apps/recipe_fe) | Frontend | React 18, Redux Toolkit, React Router, Bootstrap, `react-dotenv` | [README](./apps/recipe_fe/README.md) |
| **Mama Recipe x Orenji** | [`apps/recipe_mobile`](./apps/recipe_mobile) | Mobile | React Native 0.72, React Navigation, Redux Toolkit, Firebase Messaging, Fastlane | [README](./apps/recipe_mobile/README.md) |
| **TicKitz** | [`apps/movie_fe`](./apps/movie_fe) | Frontend | React 18, React Router, Bootstrap, Midtrans Payment Gateway | [README](./apps/movie_fe/README.md) |
| **TicKitz** | [`apps/movie_be`](./apps/movie_be) | Backend (v1) | Express.js, PostgreSQL, JWT, Joi, OMDb API | [README](./apps/movie_be/README.md) |
| **TicKitz** | [`apps/movie_be_v2`](./apps/movie_be_v2) | Backend (v2) | Express.js, Sequelize, PostgreSQL, Redis, Midtrans, Cloudinary, Swagger, Docker/K8s | [README](./apps/movie_be_v2/README.md) |
| **Peworld Hiring** | [`apps/hiring_app`](./apps/hiring_app) | Frontend | Next.js 14, React 18, Tailwind CSS, SASS | [README](./apps/hiring_app/README.md) |
| **Peworld Hiring** | [`apps/hiring_be_v2`](./apps/hiring_be_v2) | Backend (v2) | Express.js, Sequelize, PostgreSQL, Redis, Cloudinary, Nodemailer, Sentry | [README](./apps/hiring_be_v2/readMe.md) |

---

## Repository Structure

```text
bootcamp-projects-monorepo/
├── .moon/
│   └── workspace.yml              # Moon workspace & project graph configuration
├── docs/
│   └── moving-git-history.md      # Guide for importing repos with full commit history
└── apps/
    ├── recipe_be/                 # Mama Recipe x Orenji API
    ├── recipe_fe/                 # Mama Recipe Web Frontend
    ├── recipe_mobile/             # Orenji React Native Mobile App
    ├── movie_fe/                  # TicKitz Cinema Ticketing Web Frontend
    ├── movie_be/                  # TicKitz Backend v1
    ├── movie_be_v2/               # TicKitz Backend v2 (Docker & Kubernetes ready)
    ├── hiring_app/                # Peworld Hiring Web Frontend (Next.js)
    └── hiring_be_v2/              # Peworld Hiring Backend v2
```

---

## Applications

### 1. Mama Recipe x Orenji (Recipe Platform)

A recipe sharing platform for discovering, creating, saving, liking, and managing recipes across web and mobile clients backed by a shared API.

- **Backend — [`apps/recipe_be`](./apps/recipe_be)** ([README](./apps/recipe_be/README.md))
  - Express.js + Sequelize ORM + PostgreSQL with Firebase Admin (FCM & Firestore), SMTP, and Cloudinary.
  - Postman API Collection: [View docs](https://documenter.getpostman.com/view/31887036/2s9YkoeMvV) | Deployed URL: <https://mama-recipe-web-be.vercel.app>
  - Moon tasks: `install`, `dev`, `start`, `server`, `run`, `migrate-up`, `migrate-undo`
- **Web Frontend — [`apps/recipe_fe`](./apps/recipe_fe)** ([README](./apps/recipe_fe/README.md))
  - React + Redux Toolkit + React Router + Bootstrap.
  - Features: login, register, add/search recipes, edit profile/photo/password.
  - Preview: <https://recipes-web-fe.vercel.app>
  - Moon tasks: `install`, `dotenv`, `start`, `build`, `test`, `eject`
- **Mobile App (Orenji) — [`apps/recipe_mobile`](./apps/recipe_mobile)** ([README](./apps/recipe_mobile/README.md))
  - React Native 0.72 + React Navigation + Redux Toolkit + Firebase Cloud Messaging (requires JDK 17 & Android/iOS native setup; place `google-services.json` in `android/app/`).
  - Debug APK Release: [GitHub Releases](https://github.com/rizqikazukun/orenji-native-mobile/releases/tag/debug-preview)
  - Moon tasks: `install`, `start`, `android`, `ios`, `lint`, `test`, `bump-patch`, `bump-minor`, `bump-major`, `built-debug`

### 2. TicKitz (Movie Cinema Ticketing)

A movie cinema ticketing platform for browsing currently showing and upcoming movies, selecting seats, and completing ticket payments.

- **Web Frontend — [`apps/movie_fe`](./apps/movie_fe)** ([README](./apps/movie_fe/README.md))
  - React + React Router + Bootstrap with Midtrans Payment Gateway integration.
  - Preview: <https://tickitz-app.vercel.app>
  - Moon tasks: `install`, `start`, `build`, `test`, `eject`
- **Backend v1 — [`apps/movie_be`](./apps/movie_be)** ([README](./apps/movie_be/README.md))
  - Express.js + PostgreSQL (`docs/database/tickitz.sql`) + JWT auth + OMDb API integration.
  - Postman API Collection: [View docs](https://documenter.getpostman.com/view/31887036/2s9YkoeMvT) | Deployed URL: <https://tickitz-backend.vercel.app>
  - Moon tasks: `install`, `dev`, `start`, `server`
- **Backend v2 — [`apps/movie_be_v2`](./apps/movie_be_v2)** ([README](./apps/movie_be_v2/README.md))
  - Express.js + Sequelize + PostgreSQL + Redis + Midtrans + Cloudinary + Swagger UI.
  - Includes multi-platform Docker Buildx (`linux/amd64`, `linux/arm64`) and Kubernetes manifests (`k8s/`).
  - Moon tasks: `install`, `dev`, `start`, `migrate-up`, `migrate-undo`

### 3. Peworld Hiring (Tech Talent Recruitment)

A hiring platform connecting recruiters with certified tech talent.

- **Web Frontend — [`apps/hiring_app`](./apps/hiring_app)** ([README](./apps/hiring_app/README.md))
  - Next.js 14 + React 18 + Tailwind CSS + SASS.
  - Features: recruiter registration/login, talent search, and hiring workflow.
  - Preview: <https://peworld-hiring-app.vercel.app>
  - Moon tasks: `install`, `dev`, `build`, `start`, `lint`
- **Backend v2 — [`apps/hiring_be_v2`](./apps/hiring_be_v2)** ([README](./apps/hiring_be_v2/readMe.md))
  - Express.js + Sequelize + PostgreSQL + optional Redis caching + Cloudinary + Nodemailer + Sentry.
  - Includes Docker and Fly.io (`fly.toml`) deployment configuration.
  - Moon tasks: `install`, `dev`, `start`, `migrate-up`, `migrate-undo`

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- [moon](https://moonrepo.dev/docs/install) CLI
- Package managers used across apps: `npm`, `yarn` (`movie_fe`, `recipe_mobile`), `pnpm` (`movie_be_v2`)
- PostgreSQL (and Redis where applicable) for backend services
- JDK 17 + Android SDK / Xcode for `recipe_mobile`

### Running Tasks with Moon

Each app defines its own `moon.yml` tasks. Configure the app's `.env` / `.env.local` file first (refer to each app's README and `.env.example`), then run tasks from the repository root:

```bash
# Install dependencies for a specific app
moon run recipe_be:install

# Run a backend or frontend in development mode
moon run recipe_be:dev
moon run recipe_fe:start
moon run hiring_app:dev

# Run database migrations (Sequelize apps)
moon run recipe_be:migrate-up
moon run movie_be_v2:migrate-up
moon run hiring_be_v2:migrate-up

# Build or lint an app
moon run recipe_fe:build
moon run hiring_app:build
moon run hiring_app:lint
moon run recipe_mobile:lint
```

> Make sure all apps under `apps/` are registered in [`.moon/workspace.yml`](./.moon/workspace.yml) so `moon` can target them by project name.

---

## Documentation

- [Moving Git Commit History into This Monorepo](./docs/moving-git-history.md) — Step-by-step instructions for importing standalone repositories into `apps/` with full commit history intact.

---

## Contributors

[![Contributors](https://contrib.rocks/image?repo=rpratama-codes/bootcamp-projects-monorepo)](https://github.com/rpratama-codes/bootcamp-projects-monorepo/graphs/contributors)

| Contributor | GitHub | Projects |
| --- | --- | --- |
| **Rizqi Pratama** | [@rpratama-codes](https://github.com/rpratama-codes) | All apps & monorepo setup |
| **Arsyad Basofil Amri** | [@arsyad12](https://github.com/arsyad12) | `recipe_be`, `recipe_fe` (Team A Pijarcamp Batch 15) |
| **Gusti Muhammad Wardi Wanto** | [@muhwanto0123](https://github.com/muhwanto0123) | `recipe_be`, `recipe_fe` (Team A Pijarcamp Batch 15) |
| **Bilkis Ismail** | — | `movie_be_v2`, `hiring_be_v2` (Express Starterkit base) |
