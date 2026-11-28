<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=180&section=header&text=Mohan%20Lal&fontSize=70&fontAlignY=35&animation=fadeIn&fontColor=FFFFFF" alt="Mohan Lal animated header" />

<img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&weight=600&size=24&pause=1000&color=6366F1&center=true&vCenter=true&width=900&lines=Hi%2C+I%27m+Mohan+Lal;Java+Full-Stack+Developer+%C2%B7+Spring+Boot+%C2%B7+Microservices+%C2%B7+Jakarta+EE;Open-Source+Contributor+%C2%B7+Docker+%C2%B7+Kubernetes+%C2%B7+AWS;Always+Learning+%26+Building" alt="Typing animation: Mohan Lal and developer profile" />

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6366F1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mhnuk2007.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mhnuk2007-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mhnuk2007/)
[![LeetCode](https://img.shields.io/badge/LeetCode-mhnuk2007-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/mhnuk2007/)
[![GitHub](https://img.shields.io/badge/GitHub-mhnuk2007-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mhnuk2007)

<img src="https://komarev.com/ghpvc/?username=mhnuk2007&label=Profile%20Views&color=6366f1&style=flat-square" alt="Profile views" />

</div>

## 👋 About

I’m a self-taught software engineer building backend and full-stack applications with **Java, Spring Boot, Jakarta EE, and modern web technologies**. I contribute to open-source projects and enjoy solving problems in distributed systems, enterprise Java, testing infrastructure, and cloud-native development.

My recent work includes a financial-network simulator, a multi-runtime Jakarta Data TCK runner, a civic-data portal, and contributions across GlassFish, Jakarta Data, Jakarta Persistence, Eclipse JNoSQL, and other open-source projects.

---

## 🚀 Featured Projects

### 💳 [FinSim — Financial Network Simulator](https://github.com/mhnuk2007/finsim)

An open-source simulator for connecting independent banks and merchants, executing payment flows, and testing distributed financial behavior.

- Idempotent transfer workflows, retries, and forward reconciliation
- `UNKNOWN` transaction-state handling and deterministic virtual-clock replay
- Fault injection, execution traces, and double-entry ledger invariants
- Spring Modulith, PostgreSQL, Testcontainers, and ArchUnit
- React/Next.js simulation cockpit and production Caddy deployment

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-316192?style=flat-square&logo=postgresql&logoColor=white)

### ☕ [Jakarta Data TCK EE Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner)

A standalone Maven/Arquillian reactor for executing Jakarta Data 1.1 TCK suites against **Open Liberty, Eclipse GlassFish 8, and WildFly**. The project brings together managed-container execution, resource provisioning, provider adapters, and reproducible test discovery.

### 🏛️ [College Teachers Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)

A civic-data platform for the College Education Department, Government of Sindh, providing seniority rosters, institutional capacity analysis, retirement timelines, and statutory calculators.

- 8,978+ validated records across 24 cadre categories
- 390+ public degree colleges and six regional directorates
- Read-only PostgreSQL ingestion and deterministic analysis
- Next.js, React, TypeScript, PostgreSQL, and Flyway

[Live portal](https://seniorityportal.mhnuk2007.tech/) · [Official private repository](https://github.com/mhnuk2007/seniorityportal)

### ⚙️ [Distributed Job Scheduler](https://github.com/mhnuk2007/jobscheduler)

A Java project exploring distributed scheduling and exactly-once execution across worker replicas.

### 🧠 [LeetCode Practice](https://github.com/mhnuk2007/leetcodepractice)

A curated collection of 325+ Java solutions organized around data structures, algorithms, and problem-solving patterns.

---

## 🌍 Selected Open-Source Contributions

### Eclipse GlassFish

- **[PR #26323](https://github.com/eclipse-ee4j/glassfish/pull/26323) — Merged:** Added a Jakarta NoSQL TCK runner.
- **[PR #26284](https://github.com/eclipse-ee4j/glassfish/pull/26284) — Merged:** Fixed Surefire discovery for NoSQL TCK classes.
- **[PR #26218](https://github.com/eclipse-ee4j/glassfish/pull/26218) — Merged:** Added MongoDB Jakarta Data repository smoke-test coverage.

### Jakarta Data and Persistence

- **[Jakarta Data PR #1640](https://github.com/jakartaee/data/pull/1640) — Merged:** Added `QueryOptions` coverage for stateful `@Delete` repository operations.
- **[Jakarta Data PR #1567](https://github.com/jakartaee/data/pull/1567) — Merged:** Added `@QueryOptions` coverage for `@Find`, `@Query`, and `@NativeQuery`.
- **[Jakarta Data PR #1561](https://github.com/jakartaee/data/pull/1561) — Merged:** Added flush-mode coverage for `@JakartaQuery` repository methods.
- **[Jakarta Data PR #1556](https://github.com/jakartaee/data/pull/1556) — Merged:** Added TCK coverage for exceptional asynchronous completion.
- **[Jakarta Persistence PR #1221](https://github.com/jakartaee/persistence/pull/1221) — Merged:** Expanded TCK coverage for Java records as embeddables and composite primary keys.

### Eclipse JNoSQL

- **[PR #769](https://github.com/eclipse-jnosql/jnosql/pull/769) — Merged:** Implemented reusable `ServiceLoader` fallback discovery behavior.
- **[PR #768](https://github.com/eclipse-jnosql/jnosql/pull/768) — Merged:** Fixed `ConstructorBuilder` provider discovery across TCCL and defining-class-loader boundaries.
- **[PR #764](https://github.com/eclipse-jnosql/jnosql/pull/764) — Merged:** Added asynchronous repository support for `CompletionStage` return types.
- **[JNoSQL Extensions PR #209](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209) — Merged:** Fixed access to `Page.totalElements()` outside the transaction lifecycle.
- **[JNoSQL Extensions PR #210](https://github.com/eclipse-jnosql/jnosql-extensions/pull/210) — Merged:** Ported transaction-regression coverage to the main branch.

### Other Upstream Work

- **[Open Liberty PR #36370](https://github.com/OpenLiberty/open-liberty/pull/36370) — Open:** Fix for an `InMemoryUrlStreamHandler` null-safety issue during persistence-unit initialization.
- **[Jakarta Agentic AI PR #66](https://github.com/jakartaee/agentic-ai/pull/66) — Merged:** Published the Agentic AI API as an OSGi bundle.
- **[Spring Lens PR #270](https://github.com/sdlc-pro/spring-lens/pull/270) — Merged:** Added an immutable `BeanDefinitionSummary` model and tests.

---

## 🗓️ Recent Activity Highlights

- **November 2026:** Contributed the GlassFish Jakarta NoSQL TCK runner and opened a FinSim feature discussion for transfer-trace recording and a trace endpoint.
- **October 2026:** Delivered a major development period on the Seniority Portal, including pension and pay-fixation calculator integration.
- **July 2026:** Continued development on the distributed Job Scheduler and Java algorithm practice.
- **Ongoing:** Jakarta EE ecosystem contributions, FinSim development, and Java problem-solving practice.

> GitHub’s contribution graph is the best live source for overall activity; this section highlights selected work rather than duplicating a changing contribution count.

---

## 🛠️ Technical Focus

**Backend:** Java 21 · Spring Boot · Jakarta EE · REST APIs · Microservices · Spring Modulith  
**Enterprise Java:** Jakarta Data · Jakarta Persistence · Jakarta NoSQL · Arquillian · Open Liberty · GlassFish · WildFly  
**Frontend:** Angular · React · Next.js · TypeScript · Tailwind CSS  
**Data & DevOps:** PostgreSQL · Flyway · Testcontainers · Docker · Kubernetes · AWS · Terraform · GitHub Actions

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

[Portfolio](https://mhnuk2007.github.io/) · [LinkedIn](https://linkedin.com/in/mhnuk2007/) · [LeetCode](https://leetcode.com/u/mhnuk2007/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,20&height=120&section=footer" alt="Footer banner" />

</div>
