<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Omar Suleiman — Software Engineer · Cairo, Egypt" src="./assets/header-light.svg" width="100%">
</picture>

<br>

I study medicine and build web and desktop software in Cairo. At [Wareed](https://wareed.io), I work on the path from a patient’s first WhatsApp message to a confirmed appointment. Outside healthcare, I build tools for people who sell software, organize their work, or study online.

[Portfolio](https://omar.wareed.io) · [Résumé](https://omar.wareed.io/assets/omarsuleiman.pdf) · [Email](mailto:omar@wareed.io) · [Instagram](https://instagram.com/omar_suleiman14)

---

### Selected work

| Project | What it is | Links |
| :--- | :--- | :--- |
| **[OpenBoard](https://github.com/igorsyrbu/openboard)** | Open-source local-first desktop project manager with a shared Rust core, CLI, and MCP server. I built the native Windows app with WinUI 3. | [Site](https://igorsyrbu.github.io/openboard/) · [Merged PRs](https://github.com/igorsyrbu/openboard/pulls?q=is%3Apr+is%3Amerged+author%3Aomar-Suleiman14) |
| **[Max](https://max.wareed.io)** | Open-source workspace for notes, nested pages, personal databases, link graphs, and OAuth-enabled MCP connections for Claude and ChatGPT. | [App](https://max.wareed.io) · [Source](https://github.com/omar-Suleiman14/max) |
| **[Manteq](https://manteq.wareed.io)** | Merchant-of-record payment infrastructure for selling software, subscriptions, and digital downloads in EGP, with a double-entry ledger and SDKs for languages including Python, Go, and Rust. | [App](https://manteq.wareed.io) · [Open Source](https://manteq.wareed.io/open-source) |
| **[Chaos](https://chaos.fail)** | Teaching and learning platform for lessons, courses, quizzes, flashcards, live classroom games, and forms, with English/Arabic support and MCP. | [App](https://chaos.fail) · [Index](https://index.chaos.fail) |
| **[Wareed](https://wareed.io)** | Clinic management platform bringing appointment scheduling, patient WhatsApp conversations, and an AI receptionist into one workspace. | [Site](https://wareed.io) |

---

### Open-source contributions

#### [igorsyrbu/openboard](https://github.com/igorsyrbu/openboard) — Native Windows Port & Maintenance

I led the Windows port and contributed to the shared Rust core. [View my merged pull requests on GitHub](https://github.com/igorsyrbu/openboard/pulls?q=is%3Apr+is%3Amerged+author%3Aomar-Suleiman14).

- **Native Windows architecture** — Built the C# / .NET 8 / WinUI 3 client on top of the shared Rust FFI core ([PR #3](https://github.com/igorsyrbu/openboard/pull/3)), linked the CRT statically for zero-prerequisite x64/ARM64 installs ([PR #66](https://github.com/igorsyrbu/openboard/pull/66)), and fixed Windows child console window spawning for connectors and Git ([PR #226](https://github.com/igorsyrbu/openboard/pull/226)).
- **Performance** — Replaced DOM JSON deserialization across the Rust FFI boundary with direct UTF-8 `Utf8JsonReader` parsing, cutting a 10,000-task Home reload from **1,064 ms to 288 ms** (`3.7×` faster, `65%` less memory allocated) ([PR #114](https://github.com/igorsyrbu/openboard/pull/114)); eliminated duplicate startup FFI reads ([PR #119](https://github.com/igorsyrbu/openboard/pull/119)), cached brushes and skipped unchanged redraws ([PR #92](https://github.com/igorsyrbu/openboard/pull/92)), and sped up board and panel rendering ([PR #61](https://github.com/igorsyrbu/openboard/pull/61)).
- **Core & workflow features** — Added task dependencies and evidence links ([PR #77](https://github.com/igorsyrbu/openboard/pull/77)), offline import from Jira, Linear, and GitHub exports ([PR #87](https://github.com/igorsyrbu/openboard/pull/87)), local Git repository linking and commit inspection ([PR #192](https://github.com/igorsyrbu/openboard/pull/192)), board swimlanes ([PR #89](https://github.com/igorsyrbu/openboard/pull/89)), actor tracking and revert in History ([PR #71](https://github.com/igorsyrbu/openboard/pull/71), [PR #131](https://github.com/igorsyrbu/openboard/pull/131)), and batch MCP agent tools ([PR #85](https://github.com/igorsyrbu/openboard/pull/85)).
- **UI & interaction craft** — Added native spring motion ([PR #128](https://github.com/igorsyrbu/openboard/pull/128)), the Arc-style dot-matrix theme editor ([PR #72](https://github.com/igorsyrbu/openboard/pull/72)), keyboard shortcut cheat sheet and `Ctrl+K` label filtering ([PR #73](https://github.com/igorsyrbu/openboard/pull/73), [PR #191](https://github.com/igorsyrbu/openboard/pull/191)), responsive narrow-window layout ([PR #127](https://github.com/igorsyrbu/openboard/pull/127)), and resizable task panels ([PR #196](https://github.com/igorsyrbu/openboard/pull/196)).

Also contributed WebAuthn passkey registration, sign-in, and replay-protection tests to [UserJoo9/QuotaManager](https://github.com/UserJoo9/QuotaManager/pull/17).

---

### Manteq Open-Source Ecosystem

Published developer tools and multi-language SDKs for [Manteq](https://manteq.wareed.io/open-source):

- **Core & Integrations:** [manteq-node](https://github.com/omar-Suleiman14/manteq-node) · [manteq-ui](https://github.com/omar-Suleiman14/manteq-ui) · [manteq-convex](https://github.com/omar-Suleiman14/manteq-convex) · [manteq-better-auth](https://github.com/omar-Suleiman14/manteq-better-auth) · [manteq-sandbox](https://github.com/omar-Suleiman14/manteq-sandbox)
- **Language SDKs:** [Python](https://github.com/omar-Suleiman14/manteq-python) · [Go](https://github.com/omar-Suleiman14/manteq-go) · [Rust](https://github.com/omar-Suleiman14/manteq-rust) · [PHP](https://github.com/omar-Suleiman14/manteq-php) · [Ruby](https://github.com/omar-Suleiman14/manteq-ruby) · [Java](https://github.com/omar-Suleiman14/manteq-java) · [.NET](https://github.com/omar-Suleiman14/manteq-dotnet)

---

### Core Stack

`TypeScript` · `Next.js` · `React` · `Convex` · `NestJS` · `PostgreSQL` · `C# / WinUI 3` · `Rust` · `SQLite` · `Cloudflare` · `MCP`
