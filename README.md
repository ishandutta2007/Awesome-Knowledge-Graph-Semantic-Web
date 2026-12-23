# Awesome Knowledge Graph & Semantic Web

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Knowledge Graph & Semantic Web Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web?style=flat-square&logo=github&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web?style=flat-square&logo=github&color=orange" alt="Forks"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web?style=flat-square&color=green" alt="License"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web?style=flat-square&color=blue" alt="Last Commit"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web?style=flat-square&color=red" alt="Issues"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Knowledge Graph & Semantic Web market** is estimated at **$3.2B–$4.5B (2024)**, projected to reach **$12B+ by 2030** (CAGR ~22–25%), driven by GenAI grounding, enterprise data unification, and regulatory explainability demands. The sector is **moderately concentrated**: the top 5 vendors (Neo4j, AWS Neptune, TigerGraph, Stardog, Ontotext/Graphwise) capture ~60–65% of revenue, but a long tail of 20+ open-source and niche players keeps innovation distributed—no single "winner-take-all" dynamic has fully materialized yet.

---

## ☁️ SaaS / Hosted Platforms

Sorted by **company valuation/revenue (descending)**. Pricing reflects **starting tier (USD/month or hour)**; Free Tier shows **forever-free limits** or **trial duration + limits**.

| Platform | Company Size (Valuation/Revenue) | Pricing (Starting Tier) | Free Tier / Trial Limits | Model Support | Best For |
|----------|----------------------------------|-------------------------|---------------------------|---------------|----------|
| **Amazon Neptune** 🏆 | AWS (~$2.4T market cap; Neptune est. $500M+ ARR) | **$0.348/hr** (db.r5.large) ≈ **$254/mo** always-on + $0.10/GB-mo storage + $0.20/M I/O | **30-day Free Tier**: 750 hrs db.t3.medium/db.t4g.medium, 10M I/O req, 1 GB storage | Property Graph (Gremlin, openCypher), RDF (SPARQL) | AWS-native teams needing managed graph infra; accepting no built-in OWL reasoner |
| **Neo4j AuraDB** 🥈 | ~$2.2B valuation (2021 Series F); ~$200M+ ARR | **Free** (forever) → **Professional: $0.09/GB RAM/hr** ≈ $65/mo (8 GB) → **Business Critical: $0.20/GB RAM/hr** | **Free Forever**: 1 GB RAM, 5 GB storage, 1 DB, paused @ 20% rate after 7 days idle, auto-delete after 30 days inactivity | Property Graph (Cypher) | Teams wanting Neo4j without ops; accepting hourly billing & pause/resume semantics |
| **TigerGraph Savanna** 🥉 | ~$1.3B valuation (2021 Series C); ~$50M+ ARR | **Standard: $45/GB/mo** → **Business Critical: $126/GB/mo** + $0.025/GB-mo storage; instances $1–$256/hr | **Community Edition (Free, Proprietary)**: 300 GB, 16 CPUs, single server, production-eligible | Property Graph (GSQL), Graph ML | High-volume traversal & graph ML; accepting "Community" is free but not open source |
| **Stardog** | ~$300M valuation (est.); ~$30M+ ARR | **Free (1-yr renewable, proprietary)** → **Enterprise: custom** (contact sales) | **Stardog Free**: 1 node, no HA, no caching, no backups, no LDAP, no full Connectors, community support only | RDF/OWL (Reasoning), SPARQL, Property Graph | Orgs needing semantic reasoning & SPARQL; accepting "Free" is proprietary & excludes prod features |
| **Ontotext GraphDB (Graphwise)** | ~$200M valuation (est., post-merger); ~$25M+ ARR | **Free (proprietary, 2 concurrent queries)** → **Enterprise: per-CPU-core licensing** (each node licensed separately) | **GraphDB Free**: 2 concurrent queries, single node, no HA, no connectors | RDF/OWL (Reasoning), SPARQL | Enterprises needing semantic web standards; accepting proprietary core-based licensing |
| **AllegroGraph** | Private (Franz Inc.); ~$15M+ ARR (est.) | **Custom enterprise pricing**; Free edition available (verify terms) | **Free Edition**: limited features, not open source, commercial with free tier | RDF/OWL, SPARQL, Document, Neuro-symbolic AI | Secure, distributed KGs with neuro-symbolic AI for LLM enhancement |
| **TerminusDB Cloud** | ~$50M valuation (est.); ~$5M+ ARR | **Free tier** → **Pro: $49/mo** → **Team: $199/mo** → **Enterprise: custom** | **Free Forever**: 1 GB storage, 1 collaborator, public repos only | Document Graph (WOQL, GraphQL), Git-for-data | Teams wanting doc+graph with version control in cloud |
| **Fluree AI (Hosted)** | ~$40M valuation (est.); ~$3M+ ARR | **Free to start** (serverless) → **Pro: usage-based** → **Enterprise: custom** | **Free Tier**: serverless, MCP & API access, limited compute/storage | RDF/OWL (Reasoning), SPARQL, JSON-LD, Blockchain audit | Serverless semantic web with BSL→Apache 2.0 path |

> 💡 **Key**: "Free Forever" = perpetual free tier; "Free Trial" = time-limited. All pricing as of **March 2026**; verify vendor pages for latest.

---

## 🔓 Open-Source GitHub Projects

Sorted by **GitHub_Stars (descending)**. Each badge links to the repo's stargazers page. Click ★ to star!

| Project | ⭐ GitHub_Stars | License | Description | Query Lang | Best For |
|---------|---------|---------|-------------|------------|----------|
| [Neo4j Community](https://github.com/neo4j/neo4j) | <a href="https://github.com/neo4j/neo4j/stargazers"><img src="https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white" alt="Neo4j stars"/></a> | GPLv3 | Most widely adopted open-source graph DB; property graph, ACID, Cypher | Cypher (openCypher) | Widest ecosystem, accepting GPLv3 copyleft & no Enterprise features (RBAC, CDC, replicas) |
| [TerminusDB](https://github.com/terminusdb/terminusdb) | <a href="https://github.com/terminusdb/terminusdb/stargazers"><img src="https://img.shields.io/github/stars/terminusdb/terminusdb?style=social&color=white" alt="TerminusDB stars"/></a> | Apache 2.0 | Document graph DB with Git-for-data (branch, merge, diff, time-travel); JSON docs + RDF triples | WOQL, GraphQL, HTTP API | Doc convenience + graph traversal + version control under permissive license |
| [Memgraph](https://github.com/memgraph/memgraph) | <a href="https://github.com/memgraph/memgraph/stargazers"><img src="https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white" alt="Memgraph stars"/></a> | Source-available (BSL-like) | In-memory graph DB, ACID, HA replication, Cypher, stream connectors (Kafka/Pulsar), vector search, MAGE algos | Cypher | High-perf in-memory traversal + vector search; free forever, source-available |
| [FlureeDB](https://github.com/fluree/db) | <a href="https://github.com/fluree/db/stargazers"><img src="https://img.shields.io/github/stars/fluree/db?style=social&color=white" alt="FlureeDB stars"/></a> | BSL 1.1 → Apache 2.0 (4 yr) | Graph DB with blockchain audit trail; single binary/Docker; on-prem or cloud (S3+DynamoDB HA) | SPARQL, GraphQL, FlureeQL | Production-free BSL licensing with clear Apache 2.0 conversion path |
| [Apache Jena](https://github.com/apache/jena) | <a href="https://github.com/apache/jena/stargazers"><img src="https://img.shields.io/github/stars/apache/jena?style=social&color=white" alt="Apache Jena stars"/></a> | Apache 2.0 | Mature RDF framework & triple store (TDB); GeoSPARQL, OWL reasoning (Pellet/HermiT) | SPARQL | Java teams building semantic web apps with RDF/SPARQL/OWL |
| [openCypher](https://github.com/opencypher/openCypher) | <a href="https://github.com/opencypher/openCypher/stargazers"><img src="https://img.shields.io/github/stars/opencypher/openCypher?style=social&color=white" alt="openCypher stars"/></a> | Apache 2.0 | Vendor-neutral graph query language; basis for GQL standard & Neo4j Cypher evolution | Cypher | Teams wanting portable graph query language |
| [RDF4J](https://github.com/eclipse/rdf4j) | <a href="https://github.com/eclipse/rdf4j/stargazers"><img src="https://img.shields.io/github/stars/eclipse/rdf4j?style=social&color=white" alt="RDF4J stars"/></a> | BSD-3-Clause | Java RDF framework with Sail API; multiple backends (Memory, Native, Elasticsearch, SHACL) | SPARQL | Java semantic web apps needing flexible storage backends |
| [Blazegraph](https://github.com/blazegraph/database) | <a href="https://github.com/blazegraph/database/stargazers"><img src="https://img.shields.io/github/stars/blazegraph/database?style=social&color=white" alt="Blazegraph stars"/></a> | GPLv2 | High-performance RDF triple store; used by Wikidata; GPU-accelerated queries | SPARQL | Large-scale RDF workloads, Wikidata-scale deployments |
| [Apache Age](https://github.com/apache/age) | <a href="https://github.com/apache/age/stargazers"><img src="https://img.shields.io/github/stars/apache/age?style=social&color=white" alt="Apache AGE stars"/></a> | Apache 2.0 | PostgreSQL extension for graph querying; openCypher + SQL hybrid | openCypher + SQL | Teams wanting graph on PostgreSQL without separate DB |
| [Kuzu](https://github.com/kuzudb/kuzu) | <a href="https://github.com/kuzudb/kuzu/stargazers"><img src="https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white" alt="Kuzu stars"/></a> | MIT | Embedded graph DB for analytics; columnar storage, vector search, Cypher, Python/Node bindings | Cypher | Embedded analytics, ML feature engineering, local-first apps |
| [TypeDB](https://github.com/vaticle/typedb) | <a href="https://github.com/vaticle/typedb/stargazers"><img src="https://img.shields.io/github/stars/vaticle/typedb?style=social&color=white" alt="TypeDB stars"/></a> | AGPLv3 | Strongly-typed knowledge graph with type-theoretic query language (TypeQL); inference engine | TypeQL | Complex domain modeling with type safety & logical inference |
| [GraphScope](https://github.com/alibaba/GraphScope) | <a href="https://github.com/alibaba/GraphScope/stargazers"><img src="https://img.shields.io/github/stars/alibaba/GraphScope?style=social&color=white" alt="GraphScope stars"/></a> | Apache 2.0 | Unified graph computing platform (interactive, analytical, ML); Gremlin, Cypher, GraphQL | Gremlin, Cypher | Large-scale graph analytics & ML on Kubernetes |
| [Dgraph](https://github.com/dgraph-io/dgraph) | <a href="https://github.com/dgraph-io/dgraph/stargazers"><img src="https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white" alt="Dgraph stars"/></a> | Apache 2.0 (core), BSL (enterprise) | Distributed graph DB with GraphQL API; horizontal scaling, ACID, lambda functions | GraphQL, DQL | GraphQL-native apps needing distributed graph backend |
| [Oxigraph](https://github.com/oxigraph/oxigraph) | <a href="https://github.com/oxigraph/oxigraph/stargazers"><img src="https://img.shields.io/github/stars/oxigraph/oxigraph?style=social&color=white" alt="Oxigraph stars"/></a> | Apache 2.0 | Fast, compliant RDF triple store in Rust; SPARQL 1.1, memory-efficient | SPARQL | High-performance RDF/SPARQL in Rust/Python/Node |
| [Neptune-Export](https://github.com/awslabs/amazon-neptune-tools) | <a href="https://github.com/awslabs/amazon-neptune-tools/stargazers"><img src="https://img.shields.io/github/stars/awslabs/amazon-neptune-tools?style=social&color=white" alt="Neptune Tools stars"/></a> | Apache 2.0 | Utilities for Neptune: export, bulk load, query templates, CloudFormation | Gremlin, SPARQL | AWS Neptune operational tooling |
| [GraphDB-Connectors](https://github.com/Ontotext-AD/graphdb-connectors) | <a href="https://github.com/Ontotext-AD/graphdb-connectors/stargazers"><img src="https://img.shields.io/github/stars/Ontotext-AD/graphdb-connectors?style=social&color=white" alt="GraphDB Connectors stars"/></a> | Apache 2.0 | Elasticsearch, Solr, Kafka, Lucene connectors for GraphDB | SPARQL | GraphDB users needing search/streaming integration |
| [RDFLib](https://github.com/RDFLib/rdflib) | <a href="https://github.com/RDFLib/rdflib/stargazers"><img src="https://img.shields.io/github/stars/RDFLib/rdflib?style=social&color=white" alt="RDFLib stars"/></a> | BSD-3-Clause | Python library for RDF parsing, serialization, SPARQL querying | SPARQL | Python semantic web scripting & data pipelines |
| [Apache TinkerPop](https://github.com/apache/tinkerpop) | <a href="https://github.com/apache/tinkerpop/stargazers"><img src="https://img.shields.io/github/stars/apache/tinkerpop?style=social&color=white" alt="TinkerPop stars"/></a> | Apache 2.0 | Graph computing framework; Gremlin traversal language; OLTP/OLAP providers | Gremlin | Graph traversal across multiple backends (JanusGraph, Neptune, etc.) |
| [JanusGraph](https://github.com/JanusGraph/janusgraph) | <a href="https://github.com/JanusGraph/janusgraph/stargazers"><img src="https://img.shields.io/github/stars/JanusGraph/janusgraph?style=social&color=white" alt="JanusGraph stars"/></a> | Apache 2.0 | Distributed graph DB on Cassandra/HBase/Bigtable; Gremlin, TinkerPop | Gremlin | Massive-scale graphs on wide-column stores |
| [Stardog-Examples](https://github.com/stardog-union/stardog-examples) | <a href="https://github.com/stardog-union/stardog-examples/stargazers"><img src="https://img.shields.io/github/stars/stardog-union/stardog-examples?style=social&color=white" alt="Stardog Examples stars"/></a> | Apache 2.0 | Example projects, tutorials, and integrations for Stardog | SPARQL, OWL | Learning Stardog patterns & integrations |

> ⭐ **Stars_Counts** are live via badges (updated on each page load). Sort order reflects approximate ranking as of **March 2026**.

---

## 🛠️ Frameworks for Building Custom Systems

| Category | Recommendation | Why |
|----------|----------------|-----|
| **General-purpose property graph (widest ecosystem)** | [Neo4j Community](https://github.com/neo4j/neo4j) | Cypher, GPLv3, massive community — trade-off: no RBAC, CDC, replicas, multi-DB |
| **Document + Graph with Git-like version control** | [TerminusDB](https://github.com/terminusdb/terminusdb) | JSON docs + RDF triples + WOQL under Apache 2.0 — trade-off: smaller ecosystem |
| **Production-free BSL with path to Apache 2.0** | [FlureeDB](https://github.com/fluree/db) | On-prem/your cloud, blockchain audit, BSL→Apache 2.0 in 4 yrs — trade-off: no hosted DBaaS without commercial license |
| **In-memory graph + Cypher + vector search** | [Memgraph Community](https://github.com/memgraph/memgraph) | Free forever, HA, MAGE algos, stream connectors — trade-off: source-available, memory-based pricing |
| **Semantic web standards + OWL reasoning (free tier)** | [GraphDB Free](https://www.ontotext.com/products/graphdb/) / [Stardog Free](https://www.stardog.com/) | RDF/OWL/SPARQL with reasoning — trade-off: **neither is open source**, both exclude HA/backups |
| **Embedded / local-first analytics** | [Kuzu](https://github.com/kuzudb/kuzu) / [Oxigraph](https://github.com/oxigraph/oxigraph) | MIT/Apache 2.0, columnar/Rust, vector search, Python bindings — trade-off: younger ecosystems |
| **Graph on PostgreSQL** | [Apache AGE](https://github.com/apache/age) | openCypher + SQL hybrid, Apache 2.0 — trade-off: not a native graph engine |
| **Distributed graph at scale** | [JanusGraph](https://github.com/JanusGraph/janusgraph) / [GraphScope](https://github.com/alibaba/GraphScope) | Gremlin on Cassandra/K8s — trade-off: operational complexity |

---

## 📝 How to Contribute

1. 🍴 **Fork** the repo
2. ✏️ **Edit** `README.md` (follow existing table format)
3. 📋 **Include**: name, link, 1–2 sentence description, SaaS vs open-source, pricing/free tier (SaaS) or stars/license (OSS)
4. 🚀 **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- 📌 **Community-curated** — not exhaustive, not an endorsement
- 🔓 **"Free" ≠ Open Source**: 
  - **Stardog Free** — proprietary, renewable 1-yr license, excludes HA, caching, backups, LDAP, support
  - **GraphDB Free** — commercial/proprietary, 2 concurrent queries max
  - **TigerGraph Community** — free & production-eligible but **not open source**
  - **Verify licensing** before embedding in a product
- 🚫 **Neo4j Community lacks Enterprise features**: No RBAC, CDC, read replicas, multi-DB, IP filtering — AuraDB adds these at $0.09–$0.20/GB RAM/hr
- 🧠 **Amazon Neptune has no built-in OWL reasoner** — inference must run externally (HermiT, Pellet, ELK) or pre-materialized
- 💰 **GraphDB licensing is per-core** — each cluster node licensed separately; concurrent queries = licensed cores; GraphDB 11.0+ requires license request before running
- 📜 **FlureeDB BSL restriction** — free in production including inside your product; **commercial license only required to offer FlureeDB as a hosted DBaaS**; converts to Apache 2.0 after 4 years

---

## 🎯 Made for...

> **Data architects** • **Knowledge engineers** • **Developers** evaluating knowledge graph & semantic web infrastructure

Let's make graph database choices more **open**, **license-aware**, and **honestly scoped** 🚀

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every bit helps maintain and expand this resource!

Thank you for your support! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web&type=date&legend=top-left)

---

<p align="center">
  <sub>Last updated: March 2026 | <a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Semantic-Web/graphs/contributors">Contributors</a> | <a href="LICENSE">MIT License</a></sub>
</p>
