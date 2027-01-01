<p><a href="https://omar.wareed.io"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/intro-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/intro-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/intro-dark.svg"><img src="./assets/intro-light.svg" width="100%" align="top" alt="I’m Omar Suleiman. I’m a software engineer in Cairo. I build web and desktop apps and study medicine at Benha."></picture></a><a href="https://manteq.wareed.io"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/manteq-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/manteq-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/manteq-dark.svg"><img src="./assets/manteq-light.svg" width="100%" align="top" alt="I built Manteq so developers in Egypt can sell software and subscriptions in Egyptian pounds. I made it safe to retry payments without charging twice."></picture></a><a href="https://max.wareed.io"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/max-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/max-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/max-dark.svg"><img src="./assets/max-light.svg" width="100%" align="top" alt="I built Max, a private workspace for notes and databases. I started with an offline desktop app, then brought it to the web."></picture></a><a href="https://igorsyrbu.github.io/openboard/"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/openboard-windows-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/openboard-windows-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/openboard-windows-dark.svg"><img src="./assets/openboard-windows-light.svg" width="100%" align="top" alt="I helped build OpenBoard, an open-source project manager. I cut reload time for a 10,000-task board from 1,064 ms to 288 ms."></picture></a><a href="https://wareed.io"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/wareed-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/wareed-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/wareed-dark.svg"><img src="./assets/wareed-light.svg" width="100%" align="top" alt="I co-founded Wareed and built an AI receptionist that answers patient questions and books appointments over WhatsApp."></picture></a><a href="https://omar.wareed.io"><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/background-phone-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/background-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="./assets/background-dark.svg"><img src="./assets/background-light.svg" width="100%" align="top" alt="Experience At Wareed, I build clinic software. I’ve also worked as a freelance developer. I worked in customer service at Teleperformance in 2026 and in sales and support at Concentrix from 2025 to 2026. Tools I use I use TypeScript, React and Next.js for the web, and C# and Rust for desktop apps. I work with PostgreSQL, SQLite and Convex."></picture></a></p>

<p align="center"><a href="https://omar.wareed.io">Portfolio</a> &nbsp;·&nbsp; <a href="mailto:omar@wareed.io">omar@wareed.io</a> &nbsp;·&nbsp; <a href="https://omar.wareed.io/assets/omarsuleiman.pdf">Résumé</a> &nbsp;·&nbsp; <a href="https://omar.wareed.io/play">☾&nbsp;Play Dream</a></p>

<details>
<summary><b>More projects</b></summary>
<br>

- **[Chaos](https://chaos.fail)** — Lessons, courses, quizzes and live classroom games.
- **[Chaos Index](https://index.chaos.fail)** — Medical lectures and questions, searchable by module.
- **[BrideTouch](https://bridetouch.pages.dev)** — A storefront and stock dashboard for handmade goods.
- **[Our Games](https://arcade.wareed.io)** — Two-player games for people in different places.
- **[Candyssss](https://candyssss.pages.dev)** — A rose made of “I love you” in 117 languages.
- **[Mermer](https://mermereg.com)** — Find and book doctors in Egypt.
- **[Flashcards Studio](https://flashcard.chaos.fail)** — Design, study and print two-sided flashcards.
- **[OSS Studio](https://ossstudio.pages.dev)** — A 3D museum of open-source software.
- **[Quota Manager](https://github.com/UserJoo9/QuotaManager/pull/17)** — Passkey sign-in for a home internet quota manager.
- **[Pharmacy Quest](https://mnmn-52x.pages.dev)** — A pixel-art quiz game for a pharmacy presentation.
- **[Chess by Chaos](https://chess.chaos.fail)** — Play a bot, solve puzzles and analyze your games.
- **[Zarf](https://zarf.wareed.io)** — Bilingual digital wedding invitations with RSVPs and passes.

</details>

<!-- Everything above is drawn by scripts/profile.py in the portfolio repository. -->

<details>
<summary><b>Open-source contributions</b></summary>
<br>

#### [igorsyrbu/openboard](https://github.com/igorsyrbu/openboard) — Native Windows Port & Maintenance

I led the Windows port and contributed to the shared Rust core. [View my merged pull requests on GitHub](https://github.com/igorsyrbu/openboard/pulls?q=is%3Apr+is%3Amerged+author%3Aomar-Suleiman14).

- **Native Windows architecture** — Built the C# / .NET 8 / WinUI 3 client on top of the shared Rust FFI core ([PR #3](https://github.com/igorsyrbu/openboard/pull/3)), linked the CRT statically for zero-prerequisite x64/ARM64 installs ([PR #66](https://github.com/igorsyrbu/openboard/pull/66)), and fixed Windows child console window spawning for connectors and Git ([PR #226](https://github.com/igorsyrbu/openboard/pull/226)).
- **Performance** — Replaced DOM JSON deserialization across the Rust FFI boundary with direct UTF-8 `Utf8JsonReader` parsing, cutting a 10,000-task Home reload from **1,064 ms to 288 ms** (`3.7×` faster, `65%` less memory allocated) ([PR #114](https://github.com/igorsyrbu/openboard/pull/114)); eliminated duplicate startup FFI reads ([PR #119](https://github.com/igorsyrbu/openboard/pull/119)), cached brushes and skipped unchanged redraws ([PR #92](https://github.com/igorsyrbu/openboard/pull/92)), and sped up board and panel rendering ([PR #61](https://github.com/igorsyrbu/openboard/pull/61)).
- **Core & workflow features** — Added task dependencies and evidence links ([PR #77](https://github.com/igorsyrbu/openboard/pull/77)), offline import from Jira, Linear, and GitHub exports ([PR #87](https://github.com/igorsyrbu/openboard/pull/87)), local Git repository linking and commit inspection ([PR #192](https://github.com/igorsyrbu/openboard/pull/192)), board swimlanes ([PR #89](https://github.com/igorsyrbu/openboard/pull/89)), actor tracking and revert in History ([PR #71](https://github.com/igorsyrbu/openboard/pull/71), [PR #131](https://github.com/igorsyrbu/openboard/pull/131)), and batch MCP agent tools ([PR #85](https://github.com/igorsyrbu/openboard/pull/85)).
- **UI & interaction craft** — Added native spring motion ([PR #128](https://github.com/igorsyrbu/openboard/pull/128)), the Arc-style dot-matrix theme editor ([PR #72](https://github.com/igorsyrbu/openboard/pull/72)), keyboard shortcut cheat sheet and `Ctrl+K` label filtering ([PR #73](https://github.com/igorsyrbu/openboard/pull/73), [PR #191](https://github.com/igorsyrbu/openboard/pull/191)), responsive narrow-window layout ([PR #127](https://github.com/igorsyrbu/openboard/pull/127)), and resizable task panels ([PR #196](https://github.com/igorsyrbu/openboard/pull/196)).

Also contributed WebAuthn passkey registration, sign-in, and replay-protection tests to [UserJoo9/QuotaManager](https://github.com/UserJoo9/QuotaManager/pull/17).

</details>

<details>
<summary><b>Manteq SDKs and integrations</b></summary>
<br>

Published developer tools and multi-language SDKs for [Manteq](https://manteq.wareed.io/open-source):

- **Core & Integrations:** [manteq-node](https://github.com/omar-Suleiman14/manteq-node) · [manteq-ui](https://github.com/omar-Suleiman14/manteq-ui) · [manteq-convex](https://github.com/omar-Suleiman14/manteq-convex) · [manteq-better-auth](https://github.com/omar-Suleiman14/manteq-better-auth) · [manteq-sandbox](https://github.com/omar-Suleiman14/manteq-sandbox)
- **Language SDKs:** [Python](https://github.com/omar-Suleiman14/manteq-python) · [Go](https://github.com/omar-Suleiman14/manteq-go) · [Rust](https://github.com/omar-Suleiman14/manteq-rust) · [PHP](https://github.com/omar-Suleiman14/manteq-php) · [Ruby](https://github.com/omar-Suleiman14/manteq-ruby) · [Java](https://github.com/omar-Suleiman14/manteq-java) · [.NET](https://github.com/omar-Suleiman14/manteq-dotnet)

</details>

<p align="center"><a href="https://github.com/omar-Suleiman14/max">Max source</a> &nbsp;·&nbsp; <a href="https://instagram.com/omar_suleiman14">Instagram</a></p>
