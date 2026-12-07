# Case studies

Engineering write-ups for products and systems I built. Code for client and private products lives in private repositories, so these describe the problem, the architecture, the constraints, and the verification behind each build.

| Case study | Status & Type | Stack |
|---|---|---|
| [4G Phone Store](./4g-phone-store) | Client work — Live in production | Next.js · Supabase · Vercel |
| [Systemy](./systemy) | Co-founder — Pre-launch SaaS | TypeScript · Next.js · Postgres RLS · Workers · Capacitor |
| [LifeTrack AI](./lifetrack-ai) | Product — Pre-release Android + edge AI gateway | Kotlin · Jetpack Compose · SQLDelight · Cloudflare Workers · Next.js |
| [NAVA](./nava) | Client work — In Development | Next.js 16 · React 19 · TypeScript · Prisma 7 · Postgres 16 · Tailwind v4 |
| [Noor (نور · Minimalist Quran)](./noor) | Native Android app — Shipped APK build | Kotlin · Android Views · Zero runtime deps |
| [Minimalist: Reader](./minimalist-reader) | Native Android app — Shipped APK build | Kotlin · Jetpack Compose · Native `PdfRenderer` & OLE2/OOXML parsers |
| [Muslim Hub](./muslim-hub) | Native Android app — Shipped APK build | Kotlin · Jetpack Compose · `adhan` · WorkManager · Home Widgets |

**Live:** [www.4g-phone.com](https://www.4g-phone.com)

---

Most of what is interesting in these projects is not the feature list. It is the constraints: a shop
owner who needs to change 200 prices in under a minute, a database where one tenant must never read
another tenant's rows, calligraphic Arabic Kashida justification without mutating a single Quran
character, reading legacy binary Office formats without bundling heavy SDKs, and prayer alarms that
survive reboots and timezone shifts.
