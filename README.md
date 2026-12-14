# Ashrafuzzaman Khalid — Software Engineering Portfolio

**A portfolio for software built to solve real problems.** This project brings together a public portfolio, detailed engineering case studies, and a private dashboard for managing project content.

[Visit the live portfolio](https://asm-khalid.vercel.app/) · [Browse the source](https://github.com/asmkhalid111/portfolio) · [Explore my GitHub](https://github.com/asmkhalid111) · [Connect on LinkedIn](https://www.linkedin.com/in/asmkhalid101/)

![Portfolio homepage showing the introduction and featured project showcase](docs/media/portfolio-homepage.jpg)

## What this project does

- Presents selected software projects with individual case-study pages, architecture notes, and visual media.
- Reads published project content from Supabase and keeps draft content private.
- Provides an administrator-only dashboard for creating, editing, publishing, and deleting projects.
- Builds case-study material from saved project content and configured GitHub repository documentation, with media fallbacks when remote material is unavailable.
- Supports light and dark themes, responsive layouts, keyboard navigation, and reduced-motion preferences.

The site is designed as both a portfolio and a working full-stack project: its content workflow connects authenticated administration, server-side checks, database permissions, and public project pages.

## Selected work

| Project | Focus | Preview |
| --- | --- | --- |
| [BornoMala](https://asm-khalid.vercel.app/projects/bornomala) | A Bangla input method project presented through a multi-platform architecture case study. | ![BornoMala project artwork](public/project-previews/bornomala.webp) |
| [Stone Bridge Holdings](https://asm-khalid.vercel.app/projects/stone-bridge-holdings) | An interactive presentation of architectural drawings. | ![Stone Bridge Holdings project artwork](public/project-previews/stone-bridge.webp) |
| [Rainy Cityscape](https://asm-khalid.vercel.app/projects/rainy-cityscape) | An OpenGL city simulation that shifts between day and night. | ![Rainy Cityscape project artwork](public/project-previews/rainy-cityscape.webp) |
| [Web-LAN-Chat](https://asm-khalid.vercel.app/projects/web-lan-chat) | A local network chat application with real-time messaging. | ![Web-LAN-Chat project artwork](public/project-previews/web-lan-chat.webp) |

Project availability and links may change as the portfolio is updated. Visit the [live projects section](https://asm-khalid.vercel.app/#projects) for the current showcase.

## Built with

- **Web:** Next.js App Router, React, TypeScript, and authored CSS design tokens
- **Data and authentication:** Supabase PostgreSQL, Auth, Row Level Security (RLS), and `@supabase/ssr`
- **Quality:** ESLint, TypeScript checks, Vitest, React Testing Library, and Playwright
- **Hosting:** Vercel

## How it fits together

### Public site map

```mermaid
flowchart TD
    Home[Home page] --> Work[Selected projects]
    Home --> About[About and education]
    Home --> Contact[Contact links]
    Work --> Detail[Project case study]
    Detail --> Sources[Saved project content and configured GitHub README]
```

### Project publishing flow

```text
Visitor ──> Next.js pages ──> published project data ──> project and case-study pages

Admin ──> Supabase Auth ──> server-side authorization ──> project mutations
                                      │
                                      └── PostgreSQL grants and RLS
```

The public interface only exposes published projects. Admin routes and mutations require server-side authorization, while database grants and RLS provide an additional access-control layer. The browser uses a publishable Supabase key; secret keys are not needed by the application runtime.

```mermaid
flowchart LR
    Admin[Administrator] --> Login[/admin/login]
    Login --> Auth[Supabase Auth]
    Auth --> Guard[Server-side admin authorization]
    Guard --> Dashboard[/admin project dashboard]
    Dashboard --> Mutations[Create, edit, publish, or delete]
    Mutations --> DB[(Supabase Postgres with RLS)]
    DB -->|Published projects only| Public[Public home and case studies]
```

Case-study pages can combine saved project details with configured GitHub documentation and project media.

## Run locally

### Requirements

- Node.js 26 (the repository pins its version in `.nvmrc`)
- npm 11 or newer
- A Supabase project with this repository's migrations applied, or a local Supabase development stack

### Setup

```powershell
npm ci
Copy-Item .env.example .env.local
```

Set the following values in `.env.local` using your Supabase project's **publishable** connection values:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_your-key
```

For local database development, start the Supabase stack and apply the repository migrations with the Supabase CLI:

```powershell
npx supabase start
npx supabase db reset
```

Use the local API URL and publishable key printed by `supabase start` in `.env.local`. Never put a Supabase secret or service-role key in a `NEXT_PUBLIC_` variable or commit real credentials.

Start the app:

```powershell
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000). Admin access requires an administrator identity provisioned in Supabase; the app does not offer public administrator sign-up.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run lint` | Check source with ESLint |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |
| `npm test` | Run unit tests with Vitest |
| `npm run build` | Create a production build |
| `npm run test:e2e` | Run the Playwright browser suite |
| `npm run test:supabase:security` | Run the local database security checks |

Playwright's end-to-end suite starts the production server and expects the required Supabase public environment variables to be configured.

## Repository map

```text
src/app/                 App Router pages and route handlers
src/components/          Portfolio, admin, layout, and case-study UI
src/lib/                 Supabase access, project actions, and case-study assembly
supabase/migrations/     Database schema, grants, and RLS policies
tests/                   Unit, integration, and browser tests
public/project-previews/ Checked-in project preview media
docs/                    Architecture, security, testing, and milestone records
```

## Project notes

- Project and personal details should be checked against their source before being treated as current; the portfolio's content inventory records facts that still need owner verification.
- This repository contains no résumé PDF or private contact details. Keep local environment files and credentials out of Git.
- The project follows a milestone approval process. See [MVP_SCOPE.md](MVP_SCOPE.md) for the active roadmap and [docs/SECURITY.md](docs/SECURITY.md) for security guidance.

## License

No license is currently specified. Contact the repository owner before reusing this code or its project media.

