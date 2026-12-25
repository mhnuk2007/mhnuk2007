<img src="./assets/mohan-lal.svg" alt="Mohan Lal · Java Backend Engineer" width="100%" />

# Mohan Lal — Java Backend Engineer

Karachi, Pakistan · Remote

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1400&color=65E7D5&center=true&vCenter=true&width=760&height=36&lines=Java+Backend+Engineer;Spring+Boot+%C2%B7+Jakarta+EE;Distributed+Systems;Eclipse+%2F+Jakarta+EE+Open-Source+Contributor" alt="Java Backend Engineer · Spring Boot · Jakarta EE · Distributed Systems · Eclipse/Jakarta EE Open-Source Contributor" />
</p>

<p align="center">
  <a href="https://mhnuk2007.tech/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/mhnuk2007/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://finsim.mhnuk2007.tech/cockpit/">FinSim demo</a> &nbsp;·&nbsp;
  <a href="https://github.com/mhnuk2007/my-contributions">Contributions</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgresql,kafka,docker,kubernetes,react,nextjs,typescript,angular,maven,gradle&theme=dark&perline=12" alt="Java, Spring, PostgreSQL, Kafka, Docker, Kubernetes, React, Next.js, TypeScript, Angular, Maven, Gradle" />
</p>

I’m **Mohan Lal**, a self-taught Java backend engineer. I created [FinSim](https://github.com/mhnuk2007/finsim), an open-source payment network simulator built with **Spring Boot** and **React**, and I’m its [lead maintainer](https://github.com/mhnuk2007/finsim/blob/main/GOVERNANCE.md). I also write **Jakarta EE** compatibility tests — I’m especially interested in what happens when a transaction ends, a response goes missing, or two Java runtimes interpret the same API differently.

| Proof | Detail |
| --- | --- |
| **[Eclipse GlassFish 8.0.5](https://github.com/eclipse-ee4j/glassfish/releases/tag/8.0.5)** | Credited by name in the release notes and [OmniFish announcement](https://omnifish.ee/eclipse-glassfish-8-0-5/) for a [MongoDB smoke test for Jakarta Data repositories](https://github.com/eclipse-ee4j/glassfish/pull/26218) |
| **[Eclipse JNoSQL 1.1.17](https://www.eclipse.org/lists/jnosql-dev/msg00711.html)** | Thanked by name by Otavio Santana in the release announcement |
| **Upstream record** | [**19 merged pull requests** in Eclipse, Jakarta EE and Spring-ecosystem projects (21 merged upstream in total)](https://github.com/mhnuk2007/my-contributions), as of December 24, 2026 |
| **[FinSim](https://finsim.mhnuk2007.tech/cockpit/)** | Pre-alpha, synthetic-data payment simulator — [try the Simulation Cockpit](https://finsim.mhnuk2007.tech/cockpit/) |

## ▸ Eclipse release recognition

**[Eclipse JNoSQL 1.1.17](https://www.eclipse.org/lists/jnosql-dev/msg00711.html)** · Otavio Santana thanked me by name in the release announcement. I added [asynchronous repository methods](https://github.com/eclipse-jnosql/jnosql/pull/764) using `CompletionStage`, improved [service discovery across class loaders](https://github.com/eclipse-jnosql/jnosql/pull/769) and fixed [access to page totals after a transaction ends](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209).

**[Eclipse GlassFish 8.0.5](https://github.com/eclipse-ee4j/glassfish/releases/tag/8.0.5)** · My first GlassFish contribution was a [MongoDB smoke test for Jakarta Data repositories](https://github.com/eclipse-ee4j/glassfish/pull/26218). Both the release notes and the [OmniFish announcement](https://omnifish.ee/eclipse-glassfish-8-0-5/) credit that work.

## ▸ FinSim · What happens when a payment times out?

A bank credits a customer’s account, but its reply gets lost. **Can the sender safely retry?**

In [this simulated transfer](https://github.com/mhnuk2007/finsim/blob/main/docs/scenarios/lost-credit-timeout-and-recovery.yaml), FinSim records the outcome as `UNKNOWN` and blocks a new attempt until it reconciles the transfer with the receiving bank. The replay checks both balances to confirm the money moved exactly once.

You can reproduce this failure with synthetic money. Four sample banks implement the same HTTP contract in Java, Python, TypeScript and Go.

**[Try the Simulation Cockpit](https://finsim.mhnuk2007.tech/cockpit/)** · [Source](https://github.com/mhnuk2007/finsim) · [Docs](https://finsim.mhnuk2007.tech/) · [Contribute a sample bank](https://github.com/mhnuk2007/finsim/blob/main/CONTRIBUTING.md)

<details>
<summary><strong>Inside FinSim</strong> · Replay the scenario and explore the architecture</summary>

To check that the replay produces the same trace, run this from the repository root with the FinSim CLI installed.

```sh
finsim scenario run docs/scenarios/lost-credit-timeout-and-recovery.yaml --verify-replay
```

- **Accounting.** The [double-entry ledger](https://github.com/mhnuk2007/finsim/blob/main/docs/architecture/ledger.md) keeps an append-only journal in PostgreSQL. Each entry must balance independently in every currency.
- **Card payments.** A [card authorization](https://github.com/mhnuk2007/finsim/pull/296) reserves funds. You can capture part of the amount, void the hold or advance the virtual clock to test expiry.
- **Repeatability.** [Snapshots and resets](https://github.com/mhnuk2007/finsim/blob/main/docs/architecture/simulation-lifecycle.md) let you start again from a known state. A [50-scenario test suite](https://github.com/mhnuk2007/finsim/pull/294) reuses idempotency keys across runs to detect state leaking between simulations.
- **Architecture.** Spring Boot and Spring Modulith organize the backend. ArchUnit checks module boundaries, jqwik tests balance invariants, and Testcontainers runs integration tests against PostgreSQL. The React cockpit displays the transfer trace.

</details>

## ▸ Jakarta EE · Testing across Java runtimes

I built the [Jakarta Data TCK Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner) to run individual tests from the Jakarta Data 1.1 Technology Compatibility Kit (TCK) without rebuilding an application server. It uses Maven and Arquillian to launch tests and compares Surefire reports side by side.

**Why a fresh `EntityManager` matters.** During [a Jakarta Persistence review](https://github.com/jakartaee/persistence/pull/1249#discussion_r4984293750), I changed a value from `10` to `20` through JDBC. Reusing the same `EntityManager` on Hibernate hid the stale read. With a fresh one, I reproduced the same result on Hibernate and EclipseLink. A normal read returned `10`, while `CacheRetrieveMode.BYPASS` returned `20`.

<details>
<summary><strong>Runner verification</strong> · Open Liberty, GlassFish and WildFly</summary>

| Runtime | What I’ve verified |
| --- | --- |
| Open Liberty | All three async tests passed, including exceptional completion. I also verified stateful persistence tests with Derby. |
| Eclipse GlassFish 8 | Both CDI tests passed. Async and persistence testing is still in progress. |
| WildFly | The Maven module compiles. Runtime verification is pending. |

[Setup instructions and test matrix](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner/blob/main/TESTING.md)

</details>

## ▸ Selected upstream contributions

My [public contribution inventory](https://github.com/mhnuk2007/my-contributions) records **19 merged upstream pull requests in Eclipse, Jakarta EE and Spring-ecosystem projects (21 merged upstream in total)** as of December 24, 2026.

| Project | Selected merged work |
| --- | --- |
| Eclipse GlassFish | Added a [Jakarta NoSQL TCK runner](https://github.com/eclipse-ee4j/glassfish/pull/26323) for 19 suites using Arquillian and MongoDB Testcontainers. |
| Jakarta Data | Tested [async inserts with duplicate IDs](https://github.com/jakartaee/data/pull/1556) and [flush behavior for stateful deletes](https://github.com/jakartaee/data/pull/1640). |
| Jakarta Persistence | Expanded compatibility tests for [Java records as embeddables and primary keys](https://github.com/jakartaee/persistence/pull/1221). |
| Spring Lens | Added an [immutable summary of Spring bean definitions](https://github.com/sdlc-pro/spring-lens/pull/270) with validation and defensive copying. |

<details>
<summary><strong>More contributions</strong> · Class loading, query options, API design and proposed fixes</summary>

- **Eclipse JNoSQL.** After [fixing provider lookup](https://github.com/eclipse-jnosql/jnosql/pull/765), I [proposed a shared utility](https://github.com/eclipse-jnosql/jnosql/issues/766) and [migrated callers](https://github.com/eclipse-jnosql/jnosql/pull/784). See the [core](https://github.com/eclipse-jnosql/jnosql/releases/tag/1.1.17) and [extensions](https://github.com/eclipse-jnosql/jnosql-extensions/releases/tag/1.1.17) release notes.
- **Jakarta Data.** I added tests for `@QueryOptions` on [`@JakartaQuery`](https://github.com/jakartaee/data/pull/1561) and [four other repository annotations](https://github.com/jakartaee/data/pull/1567).
- **Jakarta Agentic AI.** I introduced [JSR 354 monetary amounts](https://github.com/jakartaee/agentic-ai/pull/59) in the bank transaction model and [packaged the API as an OSGi bundle](https://github.com/jakartaee/agentic-ai/pull/66).
- **Proposed fixes.** I submitted patches for [HTTP timestamp precision in Jakarta Servlet](https://github.com/jakartaee/servlet/pull/1124), [closed JAR files in GlassFish](https://github.com/eclipse-ee4j/glassfish/pull/26349) and [persistence-unit initialization in Open Liberty](https://github.com/OpenLiberty/open-liberty/pull/36370).

</details>

## ▸ More projects

- **[College Teachers Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)** · An independent civic project for educators in Sindh (not an official Government of Sindh website). It brings 8,634 officers across 24 seniority lists, retirement schedules and pension estimates into one searchable Next.js application. Source repository is private.
- **[Distributed Job Scheduler](https://github.com/mhnuk2007/jobscheduler)** · Spring Boot workers use PostgreSQL’s `FOR UPDATE SKIP LOCKED` to claim jobs concurrently. Failed jobs retry with exponential backoff and can be replayed after retries run out, supporting reliable execution across worker replicas.
- **[Online Exam & Result Management System](https://github.com/mhnuk2007/oerms)** · A Next.js interface and Spring Boot services for creating exams, submitting attempts and processing results, with Kafka for asynchronous events.

<details>
<summary><strong>Tools I use and topics I’m exploring</strong></summary>

| Area | Tools |
| --- | --- |
| Java services | Spring Boot, Spring Modulith, Spring Security, Jakarta EE, JPA, Hibernate |
| Testing | JUnit, Arquillian, Testcontainers, ArchUnit, jqwik |
| Data and messaging | PostgreSQL, MySQL, MongoDB, Flyway, Kafka, Redis |
| Frontend | TypeScript, React, Next.js, Angular, Tailwind CSS |
| Build and delivery | Maven, Gradle, Docker, GitHub Actions |

I’m also exploring Spring AI and vector search with pgvector. I keep my [Java algorithm solutions](https://github.com/mhnuk2007/leetcodepractice) organized by problem-solving pattern.

</details>

---

I’m open to **remote Java backend and enterprise Java roles**. If you’re working on payment recovery or Jakarta EE compatibility, I’d love to compare notes.

[Connect on LinkedIn](https://linkedin.com/in/mhnuk2007/) · [Visit my portfolio](https://mhnuk2007.tech/) · [LeetCode](https://leetcode.com/u/mhnuk2007/)

## ▸ GitHub stats

<p align="center">
  <img width="49%" align="top" src="https://github-readme-stats.vercel.app/api?username=mhnuk2007&show_icons=true&hide_border=true&bg_color=0b1428&title_color=65e7d5&text_color=e6edf3&icon_color=20d8ce&ring_color=20d8ce&card_width=430" alt="GitHub statistics" />
  <img width="49%" align="top" src="https://streak-stats.demolab.com/?user=mhnuk2007&hide_border=true&background=0B1428&card_width=430&card_height=195&ring=20D8CE&fire=65E7D5&currStreakLabel=65E7D5&sideLabels=E6EDF3&dates=9FB3C8&currStreakNum=E6EDF3&sideNums=E6EDF3&stroke=1E3A52" alt="GitHub contribution streak" />
</p>

<p align="center">
  <img width="880" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mhnuk2007&layout=compact&hide_border=true&bg_color=0b1428&title_color=65e7d5&text_color=e6edf3&card_width=880&langs_count=8" alt="Most used languages" />
</p>
