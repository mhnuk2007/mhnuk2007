<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=180&section=header&text=Mohan%20Lal&fontSize=70&fontAlignY=35&animation=fadeIn&fontColor=FFFFFF" alt="Mohan Lal animated header" />

<img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&weight=600&size=24&pause=1000&color=6366F1&center=true&vCenter=true&width=900&lines=Hi%2C+I%27m+Mohan+Lal;Java+Backend+%26+Distributed+Systems+Engineer;Spring+Boot+%C2%B7+Jakarta+EE+%C2%B7+TCK+Infrastructure;Open-Source+Contributor+%C2%B7+Always+Building" alt="Typing animation: Mohan Lal and developer profile" />

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6366F1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mhnuk2007.tech/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mhnuk2007-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mhnuk2007/)
[![LeetCode](https://img.shields.io/badge/LeetCode-mhnuk2007-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/mhnuk2007/)
[![GitHub](https://img.shields.io/badge/GitHub-mhnuk2007-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mhnuk2007)

<img src="https://komarev.com/ghpvc/?username=mhnuk2007&label=Profile%20Views&color=6366f1&style=flat-square" alt="Profile views" />

</div>

## 👋 About

I’m a self-taught software engineer building backend and full-stack applications with **Java, Spring Boot, Jakarta EE, and modern web technologies**. I maintain open-source developer infrastructure and contribute upstream across **Eclipse GlassFish, Jakarta Data, Jakarta Persistence, Eclipse JNoSQL, and Open Liberty**—focusing on distributed systems, transaction semantics, testing infrastructure, and multi-runtime compatibility.

---

## 🚀 Featured Projects

### 💳 [FinSim — Financial Network Simulator](https://finsim.mhnuk2007.tech/)
An open-source simulator for connecting independent financial institutions across a shared `finsim/v1` contract, running realistic payment workflows, and injecting reproducible distributed-systems failures.

- **Orchestration & Recovery:** Idempotent `DEBIT`/`CREDIT` workflows, `UNKNOWN` state handling, and ADR 0001 forward reconciliation/reversal
- **Polyglot Conformance:** Independent sample banks in **Java, Python (FastAPI), Node.js/TypeScript, and Go** verified by Hurl and `finsim verify`
- **Chaos & Replay:** Stage-targeted fault injection (`DELAY`, `TIMEOUT`, `DUPLICATE_DELIVERY`, `RESPONSE_LOST_AFTER_PROCESSING`), `DiscreteVirtualClock` virtual time, execution traces, and `jqwik` property tests
- **Architecture & Stack:** Spring Modulith, ArchUnit, PostgreSQL 17, Flyway, Testcontainers, React 19 Simulation Cockpit (`web/`), Next.js 15 Docs Hub (`site/`), and Caddy TLS deployment

[Live site](https://finsim.mhnuk2007.tech/) · [Simulation Cockpit](https://finsim.mhnuk2007.tech/cockpit/) · [Repository](https://github.com/mhnuk2007/finsim)

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-316192?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)

### ☕ [Jakarta Data TCK EE Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner)
A standalone Maven/Arquillian reactor for executing **Jakarta Data 1.1 TCK** suites against **Open Liberty, Eclipse GlassFish 8, and WildFly** without running slow monolithic server builds.

- Managed-container adapters, resource provisioning, and cross-provider Surefire comparison reporting
- Verified `AsyncTests` and `StatefulPersistenceEntityTests` on Open Liberty, `CDITests` on GlassFish 8, and WildFly reactor integration

### 🏛️ [College Teachers Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)
A civic-data platform for the College Education Department, Government of Sindh, providing seniority rosters, institutional capacity analysis, retirement timelines, and statutory calculators.

- 8,978+ validated records across 24 cadre categories, 390+ public degree colleges, and six regional directorates
- Read-only PostgreSQL ingestion, Flyway migrations, and deterministic statutory analysis
- Next.js, React, TypeScript, PostgreSQL, and Flyway

[Live portal](https://seniorityportal.mhnuk2007.tech/) · [Repository](https://github.com/mhnuk2007/seniorityportal) *(private)*

### ⚙️ [Distributed Job Scheduler](https://github.com/mhnuk2007/jobscheduler)
A Java project exploring distributed scheduling and exactly-once execution across worker replicas.

### 🧠 [LeetCode Practice](https://github.com/mhnuk2007/leetcodepractice)
A curated collection of 325+ Java solutions organized around data structures, algorithms, and problem-solving patterns.

---

## 🌍 Selected Open-Source Contributions

See the [full public GitHub contribution inventory](https://github.com/mhnuk2007/my-contributions) (snapshot: 20 Dec 2026): **236 listed contributions**—75 authored issues, 148 authored pull requests, and 13 pull requests associated with the account through GitHub's public `reviewed-by` search. The inventory covers public, indexed activity; see its README for methodology.

### Eclipse GlassFish
- **[PR #26323](https://github.com/eclipse-ee4j/glassfish/pull/26323) — Merged:** Added the Jakarta NoSQL TCK runner.
- **[PR #26218](https://github.com/eclipse-ee4j/glassfish/pull/26218) — Merged:** Added MongoDB Jakarta Data repository smoke-test coverage.

### Jakarta Data & Persistence
- **[Jakarta Data PR #1640](https://github.com/jakartaee/data/pull/1640) — Merged:** Added `QueryOptions` TCK coverage for stateful `@Delete` repository operations.
- **[Jakarta Data PR #1567](https://github.com/jakartaee/data/pull/1567) — Merged:** Added `QueryOptions` TCK coverage for `@Find`, `@Query`, `@Delete`, and `@NativeQuery`.
- **[Jakarta Data PR #1561](https://github.com/jakartaee/data/pull/1561) — Merged:** Added `QueryOptions` / flush-mode coverage for `@JakartaQuery` repository methods.
- **[Jakarta Data PR #1556](https://github.com/jakartaee/data/pull/1556) — Merged:** Added TCK coverage for exceptional asynchronous completion.
- **[Jakarta Persistence PR #1221](https://github.com/jakartaee/persistence/pull/1221) — Merged:** Expanded TCK coverage for Java records as embeddables.

### Eclipse JNoSQL
- **[PR #784](https://github.com/eclipse-jnosql/jnosql/pull/784) & [PR #780](https://github.com/eclipse-jnosql/jnosql/pull/780) — Merged:** Migrated service discovery consumers to `ServiceDiscovery`.
- **[PR #769](https://github.com/eclipse-jnosql/jnosql/pull/769) — Merged:** Implemented reusable `ServiceLoader` fallback discovery behavior.
- **[PR #768](https://github.com/eclipse-jnosql/jnosql/pull/768) — Merged:** Fixed `ConstructorBuilder` provider discovery across TCCL and defining-class-loader boundaries.
- **[PR #764](https://github.com/eclipse-jnosql/jnosql/pull/764) — Merged:** Added asynchronous repository support for `CompletionStage` return types.
- **[JNoSQL Extensions PR #209](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209) & [PR #210](https://github.com/eclipse-jnosql/jnosql-extensions/pull/210) — Merged:** Fixed `Page.totalElements()` access outside the transaction lifecycle and added regression tests.

### Other Upstream Work
- **[Open Liberty PR #36370](https://github.com/OpenLiberty/open-liberty/pull/36370) — Open:** Fix for an `InMemoryUrlStreamHandler` null-safety issue during persistence-unit initialization.
- **[Jakarta Agentic AI PR #66](https://github.com/jakartaee/agentic-ai/pull/66) — Merged:** Published the Agentic AI API as an OSGi bundle.
- **[Jakarta Agentic AI PR #59](https://github.com/jakartaee/agentic-ai/pull/59) — Merged:** Added JSR 354 `MonetaryAmount` support to `BankTransaction`.
- **[Spring Lens PR #270](https://github.com/sdlc-pro/spring-lens/pull/270) — Merged:** Added an immutable `BeanDefinitionSummary` model and tests.

---

## 🗓️ Recent Activity Highlights
- **December 2026 — FinSim:** Completed Milestone 1 and continued shipping Milestone 2. Recent documentation and site updates include [PR #296](https://github.com/mhnuk2007/finsim/pull/296) for issue [#204](https://github.com/mhnuk2007/finsim/issues/204), [PR #293](https://github.com/mhnuk2007/finsim/pull/293) and [PR #294](https://github.com/mhnuk2007/finsim/pull/294) for [issue #32](https://github.com/mhnuk2007/finsim/issues/32), and accepted [ADR 0008 in PR #278](https://github.com/mhnuk2007/finsim/pull/278). FinSim's live site and [Simulation Cockpit](https://finsim.mhnuk2007.tech/cockpit/) support its cross-language sample banks, reproducible fault injection, and scenario replay.
- **December 2026 — Jakarta Data TCK infrastructure:** Continued work on the [Jakarta Data TCK EE Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner), including cross-provider Surefire comparison reporting and CI smoke-test coverage for enterprise Java runtimes.
- **December 2026 activity snapshot:** GitHub recorded 30 commits in FinSim, 13 in `springboot4`, 9 in the Jakarta Data TCK EE Runner, 5 in the Seniority Portal, 4 in this portfolio, and 3 in the profile repository. These are dated repository activity counts, not counts of merged upstream contributions.
- **November 2026:** Merged GlassFish Jakarta NoSQL TCK runner (`#26323`), Jakarta Data (`#1640`), and Jakarta Persistence (`#1221`) TCK contributions; opened Open Liberty `#36370`; launched FinSim's architecture, conformance suite, and contributor program.
- **October 2026:** Delivered a major development release on the Seniority Portal, including pension and pay-fixation calculator integration.
- **August–September 2026:** Landed multiple Jakarta Data TCK, Eclipse JNoSQL class-loading/async, and Jakarta Agentic AI contributions.

> GitHub’s contribution graph is the best live source for overall activity; this section highlights selected milestones rather than duplicating a changing contribution count.

---

## 🛠️ Technical Focus
- **Backend:** Java 21 · Spring Boot · Jakarta EE · REST APIs · Microservices · Spring Modulith · Python (FastAPI) · Go
- **Enterprise Java:** Jakarta Data · Jakarta Persistence · Jakarta NoSQL · Arquillian · Open Liberty · GlassFish · WildFly
- **Frontend:** React · Next.js · Angular · TypeScript · Tailwind CSS
- **Data & DevOps:** PostgreSQL · Flyway · Testcontainers · Docker · Caddy · Kubernetes · AWS · Terraform · GitHub Actions

I’m especially interested in distributed financial workflows, transaction semantics, service discovery, class loading, TCK development, and reliable testing across runtimes.

---

## 📈 GitHub Analytics
<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=mhnuk2007&show_icons=true&theme=react&bg_color=0D1117&hide_border=true" alt="GitHub statistics" />
<img src="https://streak-stats.demolab.com/?user=mhnuk2007&theme=react&background=0D1117&ring=6366F1&fire=6366F1&currStreakLabel=6366F1&hide_border=true" alt="GitHub contribution streak" />

</div>

---

<div align="center">

**Open to backend engineering, enterprise Java, full-stack development, and open-source collaboration.**

[Portfolio](https://mhnuk2007.tech/) · [FinSim Live](https://finsim.mhnuk2007.tech/) · [LinkedIn](https://linkedin.com/in/mhnuk2007/) · [LeetCode](https://leetcode.com/u/mhnuk2007/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=120&section=footer" alt="Footer banner" />

</div>