# 🤝 Contributing

We welcome contributions to OurHome! Whether you are fixing a bug, adding a new feature, improving documentation, or testing integrations, this guide will help you get started.

---

### ⚡ At a glance

| Area | Repository | Tech stack |
| --- | --- | --- |
| ⚡ **Web application** | [OurHome](https://github.com/EOSOClub/OurHome) | Next.js 16, React 19, TypeScript, Prisma 6, Tailwind CSS v4 |
| 📱 **Android app** | [OurHomeApp](https://github.com/EOSOClub/OurHomeApp) | Kotlin 2.4, Jetpack Compose (Material 3), WorkManager |
| 🧰 **Services** | [OurHomeServices](https://github.com/EOSOClub/OurHomeServices) | Docker Compose (MongoDB, Paperless-ngx, Proton Bridge) |
| 📖 **Documentation** | [OurHome.wiki](https://github.com/EOSOClub/OurHome/wiki) | GitHub Markdown, Mermaid diagrams |

---

## How to contribute

```mermaid
flowchart LR
    Fork["1. Fork / Branch<br/>git checkout -b feature/xyz"] --> Code["2. Develop & Test<br/>npm run test<br/>npm run typecheck"]
    Code --> Commit["3. Commit Changes<br/>Clean commit messages"]
    Commit --> Push["4. Push & PR<br/>Open Pull Request"]
    Push --> Review["5. Code Review<br/>Merge into main"]
```

### 1. Reporting bugs
- **In-app reporting**: If you are using OurHome, open the account menu (tap your emoji or initials; in the Android app, the **⋮** menu) and tap **Report a bug**. This notifies your **Head of House**, who passes real problems on to GitHub.
- **GitHub Issues**: If you have verified a bug in the code, open an issue on the [OurHome Issue Tracker](https://github.com/EOSOClub/OurHome/issues). Include your environment details (browser, Android version, Docker setup), reproduction steps, expected outcome, and relevant server log excerpts.

### 2. Suggesting enhancements
Feature requests and architectural ideas are discussed in GitHub Issues. Before starting work on large features, open an issue to discuss design decisions, data models, and compatibility with the companion Android app.

### 3. Submitting pull requests
1. Fork or clone the relevant repository.
2. Create a focused topic branch (e.g., `git checkout -b feature/calendar-export` or `git checkout -b fix/recurrence-calc`).
3. Follow the code standards below.
4. Run the checks below yourself. There's no automated CI on the repositories yet, so nothing runs them for you.
5. Submit a pull request against the `main` branch with a clear description of the problem and solution.

---

## Architectural & coding guidelines

To maintain stability across the ecosystem, all contributions must follow these core principles:

### Web application rules
- **This isn't the Next.js you may know**: the web app uses **Next.js 16**, which has breaking changes from older versions (for example, middleware is now `src/proxy.ts`). Read the relevant guide in `node_modules/next/dist/docs/` before writing code, and heed deprecation notices.
- **Strict layering**: Never write business logic or database queries inside route handlers (`src/app/api/**`). Route handlers must only parse input and delegate to domain services (`src/server/services/**`).
- **Scoped multi-tenancy**: Every database query affecting household data must filter by `householdId`. The household ID must be resolved exclusively from the authenticated user's session (`requireUser` or `withAuth`), never accepted from client-supplied URL queries or request bodies.
- **Schema validation**: Validate all incoming API payloads using strict Zod schemas (`src/lib/validation/**`).
- **Audit ledger logging**: Any service function that creates, updates, or deletes household state must append an entry to the `ActivityEntry` ledger via `logActivity`.
- **Pure engines**: Keep calculation engines (such as recurrence scheduling and points formulas) pure with zero I/O or database dependencies, ensuring they can be unit-tested thoroughly.

### Synchronization with the Android app
- **Keep the mirrored rules in sync**: several pure rule files exist in both repositories and must change together:

  | Web (`src/lib/`) | Android (`data/`) |
  | --- | --- |
  | `permissions.ts` | `Permissions.kt` |
  | `features.ts` | `Features.kt` |
  | `places.ts` | `Places.kt` |
  | `taskPoints.ts` | `TaskPoints.kt` |
  | `profile.ts` | `ProfileStyle.kt` |
  | `requestAttention.ts` | `RequestAttention.kt` |
  | `location.ts` (live check labels, `fixAge`) | `Location.kt` |

  If you change one side, update the other in the same piece of work.
- **Old app versions keep running**: phones update when people choose to, so the API should keep accepting what older app builds send (the code has several examples, such as media requests that still call the old "accept" step).
- **Privacy-preserving push**: Push notifications sent via Google Firebase Cloud Messaging must remain content-free wake-up pings (`{ type: "sync", reason }`, or for live location checks `{ type: "live_check" | "live_check_stop", checkId }`). Never include personal names, tasks, places, locations or financial amounts in external push payloads; the phone fetches those from the server.

---

## Testing requirements

All contributions must pass automated quality gates prior to review:

### Web application checks
Run the following commands from the project root:
```bash
npm run typecheck      # Ensures zero TypeScript errors (tsc --noEmit)
npm run lint           # Verifies ESLint coding standards
npm run test           # Executes the complete Vitest test suite
```

### Android companion app checks
Run Gradle checks from the Android project root:
```bash
./gradlew testDebugUnitTest assembleDebug
```

---

## Improving this wiki

The wiki is the one documentation hub for all three projects, and it's written for **household members first**, not developers:
- Use plain words and explain any technical term the first time it appears.
- Prefer short step-by-step lists, and match the labels people actually see on screen.
- Keep developer detail on the Self-hosting and Development pages.
- Link pages as `[Text](Page-Name)`. The shared navigation is in `_Sidebar.md`, and `_Footer.md` is shown at the bottom of every page. A new page goes in **both** the sidebar and [Home](Home).
- End each page with "**Next:** [page] · Back to [Home](Home)", following the sidebar order.
- Give any page longer than a couple of screens an **On this page** list of its sections, just under the introduction.
- **Screenshots** go in the `images/` folder and are linked as `![What the picture shows](images/name.png)`. Use the app's default (dark) look and a made-up demo household, **never real names, bills or addresses**. A picture still to be taken is marked with an `IMAGE PLACEHOLDER` comment giving its file name; replace the whole placeholder block when you add it.

## Development guides

For detailed, step-by-step instructions on setting up your local environment and running scripts, see:

- [Web App Development](Web-App-Development): Setting up Next.js, local MongoDB replica sets, Prisma commands, and test runners.
- [Android App Development](Android-App-Development): Building and running the Android app.
- [Architecture](Architecture): Comprehensive deep dive into the platform design, data models, and services.
- [Self-hosting Overview](Self-hosting-Overview): Understanding Docker container topology and microservice orchestration.

---

**Next:** [Web App Development](Web-App-Development) · Back to [Home](Home)
