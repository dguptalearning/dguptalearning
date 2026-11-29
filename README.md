# Hi, I'm Dhruv Gupta
 
**Senior Software Engineer · Apache Kafka & Kafka Streams · Java & Spring Boot · Event-Driven Distributed Systems**
 
I build event-driven systems on Apache Kafka that keep data moving, and keep it correct when something fails. I'm a Team Leader at Michelin in Pune, with 11 years in distributed systems. For the last three, I've led Kafka delivery across finance, supply chain and customs, and mentored a team of 10 engineers.
 
[Portfolio](https://YOUR-USERNAME.github.io) · [LinkedIn](https://www.linkedin.com/in/dhruvgupta1990) · dguptalearning@gmail.com
 
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
 
## The kind of topology I build
 
Events are re-keyed, deduplicated over a two-hour window, and enriched from a GlobalKTable, so a record on any partition finds its reference data.
 
```mermaid
flowchart TD
    E[["events topic"]] --> RK["re-key & repartition"]
    RK --> D[("dedup<br/>2-hour window store")]
    D --> EN["enrich<br/>custom processor"]
    EN --> O[["enriched topic"]]
    R[["reference topic"]] --> RK2["re-key<br/>selectKey"]
    RK2 --> G[("GlobalKTable<br/>full table per instance")]
    G -. lookup .-> EN
```
 
## Highlights
 
| | |
| --- | --- |
| **15+** | greenfield Kafka microservices delivered |
| **approx. 1,000** | concurrent requests at sub-2-second p90 latency |
| **8M** | record updates processed a month |
| **30%** | fewer delivery errors after moving from Scrum to Kanban |
| **10** | engineers mentored on Kafka and system design |
 
## Selected work
 
- **Enrichment and deduplication in Kafka Streams.** A reference topic re-keyed into a GlobalKTable, so lookups work from any partition without co-partitioning. Key-based dedup over a 2-hour windowed state store, with retention keeping state bounded.
- **Burst traffic without data loss.** Upstream batch bursts caused production consumer lag. I fixed it with a custom Kafka Streams routing topology and Kubernetes Horizontal Pod Autoscaling, and the approach became the platform standard for burst traffic.
- **A high-concurrency Spring Boot service.** On Oracle and PostgreSQL with Redis caching and explicit concurrency control, it handles approx. 1,000 concurrent requests at sub-2-second p90 latency. Recognised with Michelin's Bronze Medal.
- **Catching silent failures.** Monitoring on consumer lag, error rates and paused-stream detection, with a dead-letter queue and Splunk alerting, so failed messages are replayed without data loss.
- **Kafka patterns other teams reuse.** Event contracts, delivery semantics (exactly-once, at-least-once) and stream topologies, standardised across 15+ services.
## Experience
 
| Period | Role | Company |
| --- | --- | --- |
| Oct 2024 – now | Team Leader | Michelin India, Pune |
| Jun 2023 – Sep 2024 | Technical Lead | Michelin India, Pune |
| Aug 2020 – May 2023 | Application Lead | Netrix Global, Pune |
| Nov 2019 – Aug 2020 | Product Engineer | Odek Appcraft, Pune |
| Dec 2017 – Nov 2019 | Software Engineer | Netrix Global, Mumbai |
| Jul 2015 – Nov 2017 | Software Engineer | mPhatek Systems, Pune |
 
## Now building
 
- **LLM code review gate.** A Python tool that checks each commit against business requirements and architectural standards, as an automated CI/CD quality gate.
- **Java project scaffolding.** A generator built with GitHub Copilot and prompt engineering that sets up a standard Java project from a few inputs.
## Skills
 
**Streaming:** Kafka, Kafka Streams (DSL, Processor API, KTable, GlobalKTable, windowed state stores), Kafka Connect, exactly-once semantics, consumer groups, partitioning, DLQs, Apache Storm\
**Languages:** Java, Spring Boot, Spring MVC, Spring Data, Go, Python, SQL\
**Architecture:** distributed systems, microservices, event-driven architecture, system design (HLD/LLD), OpenAPI\
**Data:** PostgreSQL, Oracle, MongoDB, Redis, Elasticsearch\
**Cloud and ops:** Kubernetes (HPA), Docker, Git, CI/CD, Azure, Splunk, Grafana
 
## Recognition
 
- Speaker, Michelin internal Kafka Summit: Kafka Streams and event-driven architecture
- Bronze Medal, Michelin (Feb 2026)
- Confluent Fundamentals for Apache Kafka (Apr 2024)
- Professional Scrum Master I, Scrum.org (Sep 2024)
---
 
Happy to talk about stream processing, event-driven architecture or Kafka at scale. Find me on [LinkedIn](https://www.linkedin.com/in/dhruvgupta1990).
 
