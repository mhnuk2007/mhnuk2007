<div align="center">

# Mohan Lal

**Java Backend Engineer · Jakarta EE Contributor · Open-Source Maintainer**

[![Portfolio](https://img.shields.io/badge/Portfolio-mhnuk2007.tech-6366F1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mhnuk2007.tech/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mhnuk2007-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mhnuk2007/)
[![GitHub](https://img.shields.io/badge/GitHub-mhnuk2007-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mhnuk2007)
[![LeetCode](https://img.shields.io/badge/LeetCode-mhnuk2007-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/mhnuk2007/)

<img src="https://komarev.com/ghpvc/?username=mhnuk2007&label=Profile%20Views&color=6366f1&style=flat-square" alt="Profile views" />

</div>

## 👋 About

I am a self-taught software engineer focused on **Java, Spring Boot, Jakarta EE, distributed systems, cloud-native infrastructure, and open-source development**.

My work spans financial-network simulation, enterprise Java runtimes, Jakarta Data and Persistence TCK coverage, NoSQL repository infrastructure, Docker and Kubernetes deployments, PostgreSQL, AWS, and Terraform.

I am interested in the design of systems that must remain correct under concurrency, retries, failures, idempotency violations, distributed state transitions, and infrastructure errors.

---

## 🚀 Featured Projects

### 💳 [FinSim — Financial Network Simulator](https://github.com/mhnuk2007/finsim)

An open-source simulator for connecting independent banks and merchants, executing payment flows, and testing distributed financial behavior.

**Core areas:**

- Idempotent transfer workflows and forward reconciliation
- `UNKNOWN` transaction-state handling
- Deterministic fault injection and virtual-clock replay
- Double-entry ledger and conservation invariants
- Dynamic network discovery and participant contracts
- Execution traces and observability
- Spring Modulith, PostgreSQL, Testcontainers, and ArchUnit
- React/Next.js cockpit and production Caddy deployment

[![Repository](https://img.shields.io/badge/GitHub-FinSim-181717?style=flat-square&logo=github)](https://github.com/mhnuk2007/finsim)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-316192?style=flat-square&logo=postgresql&logoColor=white)

---

### ☕ [Jakarta Data TCK EE Runner](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner)

A standalone Maven/Arquillian reactor for running Jakarta Data 1.1 TCK suites across enterprise Java runtimes.

**Supported runtimes:**

- Open Liberty
- Eclipse GlassFish 8
- WildFly

The runner covers dynamic resource provisioning, managed-container lifecycle management, Surefire discovery, provider adapters, and reproducible TCK execution across Java runtimes.

[![Repository](https://img.shields.io/badge/GitHub-TCK_Runner-181717?style=flat-square&logo=github)](https://github.com/mhnuk2007/jakarta-data-tck-ee-runner)
![Jakarta Data](https://img.shields.io/badge/Jakarta_Data-1.1-007396?style=flat-square&logo=eclipse&logoColor=white)
![Arquillian](https://img.shields.io/badge/Arquillian-Managed-4C9A2A?style=flat-square)

---

### 🏛️ [College Teachers Seniority & Retirement Portal](https://seniorityportal.mhnuk2007.tech/)

A civic-data platform for the College Education Department, Government of Sindh. It provides analytical access to seniority rosters, institutional capacity, retirement timelines, and statutory calculators.

**Highlights:**

- 8,978+ validated records across 24 cadre categories
- 390+ public degree colleges and six regional directorates
- Read-only PostgreSQL ingestion and deterministic analyses
- Retirement, pension, and pay-fixation calculators
- Next.js, React, TypeScript, PostgreSQL, and Flyway
- Responsive interface with accessibility and dark-mode support

[![Live](https://img.shields.io/badge/Live_Site-Visit-0284C7?style=flat-square&logo=google-chrome&logoColor=white)](https://seniorityportal.mhnuk2007.tech/)
[![Private Repository](https://img.shields.io/badge/Source-Private_Official_Repository-yellow?style=flat-square&logo=github&logoColor=black)](https://github.com/mhnuk2007/seniorityportal)

---

## 🌍 Selected Open-Source Contributions

### Eclipse GlassFish

- **[PR #26323](https://github.com/eclipse-ee4j/glassfish/pull/26323) — Merged:** Added a Jakarta NoSQL TCK runner.
- **[PR #26284](https://github.com/eclipse-ee4j/glassfish/pull/26284) — Merged:** Fixed Surefire discovery for NoSQL TCK classes.
- **[PR #26218](https://github.com/eclipse-ee4j/glassfish/pull/26218) — Merged:** Added MongoDB Jakarta Data repository smoke-test coverage.

### Jakarta Data

- **[PR #1640](https://github.com/jakartaee/data/pull/1640) — Merged:** Completed `QueryOptions` coverage for stateful `@Delete` repository operations.
- **[PR #1567](https://github.com/jakartaee/data/pull/1567) — Merged:** Added `@QueryOptions` coverage for `@Find`, `@Query`, and `@NativeQuery`.
- **[PR #1561](https://github.com/jakartaee/data/pull/1561) — Merged:** Added flush-mode coverage for `@JakartaQuery` repository methods.
- **[PR #1556](https://github.com/jakartaee/data/pull/1556) — Merged:** Added TCK coverage for exceptional asynchronous completion.

### Eclipse JNoSQL

- **[PR #769](https://github.com/eclipse-jnosql/jnosql/pull/769) — Merged:** Implemented reusable `ServiceLoader` fallback discovery behavior.
- **[PR #768](https://github.com/eclipse-jnosql/jnosql/pull/768) — Merged:** Fixed `ConstructorBuilder` provider discovery across TCCL and defining-class-loader boundaries.
- **[PR #764](https://github.com/eclipse-jnosql/jnosql/pull/764) — Merged:** Added asynchronous repository support for `CompletionStage` return types.
- **[PR #209](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209) — Merged:** Fixed access to `Page.totalElements()` outside the transaction lifecycle.
- **[PR #210](https://github.com/eclipse-jnosql/jnosql-extensions/pull/210) — Merged:** Ported transaction-regression coverage to the main branch.

### Jakarta Persistence

- **[PR #1221](https://github.com/jakartaee/persistence/pull/1221) — Merged:** Expanded TCK coverage for Java records as embeddables and composite primary keys.

### Open Liberty

- **[PR #36370](https://github.com/OpenLiberty/open-liberty/pull/36370) — Open:** Investigating an `InMemoryUrlStreamHandler` null-safety issue in persistence-unit initialization.

### Other Upstream Work

- **[Jakarta Agentic AI PR #66](https://github.com/jakartaee/agentic-ai/pull/66) — Merged:** Published the Agentic AI API as an OSGi bundle.
- **[Spring Lens PR #270](https://github.com/sdlc-pro/spring-lens/pull/270) — Merged:** Added immutable `BeanDefinitionSummary` modeling and tests.

---

## 🛠️ Technical Focus

### Backend & Distributed Systems

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3_%26_4-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-6DB33F?style=flat-square)
![Microservices](https://img.shields.io/badge/Microservices-FF6B6B?style=flat-square)

- Distributed financial workflows and finite-state machines
- Idempotency, retry, reconciliation, and duplicate-effect prevention
- REST APIs, OpenAPI, transactions, concurrency, and failure modeling
- Spring Modulith and ArchUnit architecture boundaries

### Jakarta & Enterprise Java

![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-007396?style=flat-square&logo=eclipse&logoColor=white)
![Open Liberty](https://img.shields.io/badge/Open_Liberty-006699?style=flat-square&logo=ibm&logoColor=white)
![GlassFish](https://img.shields.io/badge/GlassFish-E25B1D?style=flat-square&logo=eclipse&logoColor=white)
![WildFly](https://img.shields.io/badge/WildFly-CC0000?style=flat-square&logo=redhat&logoColor=white)

- Jakarta Data, Persistence, NoSQL, and TCK development
- Arquillian managed-container testbeds
- Maven reactor and Surefire configuration
- OSGi, service discovery, class loading, and provider fallbacks

### Web, Cloud & DevOps

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-316192?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon&logoColor=FF9900)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

---

## 📈 GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=mhnuk2007&show_icons=true&theme=react&bg_color=0D1117&hide_border=true" alt="GitHub statistics" />
<img src="https://streak-stats.demolab.com/?user=mhnuk2007&theme=react&background=0D1117&ring=6366F1&fire=6366F1&currStreakLabel=6366F1&hide_border=true" alt="GitHub contribution streak" />

</div>

---

<div align="center">

**Open to backend engineering, enterprise Java, and open-source collaboration.**

[![Portfolio](https://img.shields.io/badge/Portfolio-mhnuk2007.tech-6366F1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mhnuk2007.tech/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mhnuk2007/)
[![GitHub](https://img.shields.io/badge/GitHub-mhnuk2007-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mhnuk2007)

</div>
