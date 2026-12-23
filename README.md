# Awesome-Knowledge-Graph-Semantic-Web

# Top Knowledge Graph & Semantic Web Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Property Graphs, RDF Triple Stores & Self-Hosted Knowledge Graph Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Knowledge Graph & Semantic Web**. These tools store and query connected data—entities, relationships, and ontologies—so applications can traverse networks, infer new facts through reasoning, and ground AI systems in structured domain knowledge.

**Examples** include Neo4j Aura, Amazon Neptune, Stardog, Ontotext GraphDB, TigerGraph, AllegroGraph, TerminusDB, Fluree, Memgraph, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but uneven open-source presence**, shaped heavily by licensing choices. **Neo4j Community Edition** is the most widely adopted open-source graph database (GPLv3) with the Cypher query language . **TerminusDB** is fully open source under Apache 2.0—combining document convenience with graph traversal and Git-like version control . **FlureeDB** is source-available under BSL 1.1, free to use in production including inside your own product, converting to Apache 2.0 after four years . **Memgraph Community Edition** is source-available, free forever, with full in-memory graph and Cypher support . The gap versus SaaS is **managed operations and enterprise features**—Neo4j Aura provides pause/resume, daily snapshots, and cloning , while Stardog Free is **not open source** and excludes high availability, caching, backups, and LDAP .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Neo4j AuraDB](https://neo4j.com/cloud/platform/aura-graph-database/)**  
  **Fully managed graph database with consumption-based hourly billing**—tiers include **Free** (no credit card, free forever), **Professional** (from **$0.09/GB RAM/hour**), **Business Critical** (from **$0.20/GB RAM/hour**), and **Aura VDC** (quote-based) . **Included**: compute, storage, backups, and daily snapshots. **Paused databases** bill at **20% normal rate**; Free-tier databases without activity for **30 days are deleted** . **14-day trial** with **$150 credit** on Professional/Business Critical . **Best for**: teams wanting Neo4j's graph capabilities without operating infrastructure—accepting hourly billing and pause/resume semantics.

- **[Amazon Neptune](https://aws.amazon.com/neptune/)**  
  **Managed graph database supporting property graphs (Gremlin, openCypher) and RDF (SPARQL)**—runs a cluster with a primary instance and up to **15 read replicas** . **Critical limitation**: **no built-in OWL reasoner**—ontology inference must run externally (HermiT, Pellet, ELK) or be pre-materialized before load . **Pricing**: on-demand **db.r5.large at $0.348/hour** (~$254/month always-on), storage **$0.10/GB-month**, I/O **$0.20/million requests** . **Free tier**: 750 hours db.t3.medium/db.t4g.medium, 10M I/O requests, 1 GB storage for 30 days . **Best for**: AWS-native teams needing managed graph infrastructure—accepting no reasoner and AWS-only hosting.

- **[Stardog](https://www.stardog.com/)**  
  **Enterprise Knowledge Graph platform with OWL reasoning and SPARQL**—**Stardog Free is available at no cost but is NOT open source**—renewable 1-year license, usable commercially . **Critical exclusions from Free**: no high availability, no caching, no backups, no LDAP integration, no full Connectors, no support packages—community support only . **Enterprise** adds HA, caching, backups, LDAP, dedicated Customer Success, and Solutions Architects . **Best for**: organizations needing semantic reasoning and SPARQL—accepting that "Free" is not open source and excludes production-critical features.

- **[Ontotext GraphDB (Graphwise)](https://www.ontotext.com/products/graphdb/)**  
  **RDF triplestore with OWL reasoning and SPARQL**—**GraphDB Free** is **commercial & free to use** (proprietary, not open source), limited to **two concurrent queries** . **Enterprise Edition** adds HA clustering (Raft consensus), Solr/Elasticsearch/OpenSearch/Kafka connectors, and scales to billions of statements . **Licensing**: per-server-CPU-core—each cluster node must be licensed separately; concurrent queries equal licensed cores . **From GraphDB 11.0**: must request a license before running . **Best for**: enterprises needing semantic web standards (RDF/OWL/SPARQL) with a free tier for evaluation—accepting proprietary licensing and core-based concurrency limits.

- **[TigerGraph Savanna](https://www.tigergraph.com/)**  
  **Cloud-native graph platform launched January 2025**—independent storage/compute scaling with nine prebuilt solution kits . **Pricing**: **$45/GB/month** standard, **$126/GB/month** Business Critical; storage **$0.025/GB-month** separately; hourly instances from **$1.00 (2 CPUs)** to **$256.00 (512 CPUs)** . **Critical licensing distinction**: **Community Edition is free and production-eligible** (capped at 300GB, 16 CPUs, single server) but **is NOT licensed as open source**—TigerGraph claims no OSS license for the product itself . **Best for**: teams needing high-volume traversal and graph ML—accepting that "Community Edition" is free but proprietary.

- **[AllegroGraph](https://allegrograph.com/)**  
  **Horizontally distributed graph and document database**—positioned as "The Most Secure Knowledge Graph Platform" with Neuro-symbolic AI for LLM enhancement . **Pricing**: custom enterprise; free edition available (verify terms—AllegroGraph is commercial with free tier, not open source). **Best for**: organizations needing secure, distributed knowledge graphs with neuro-symbolic AI capabilities.

## Open-Source GitHub Projects

- **[Neo4j Community Edition](https://github.com/neo4j/neo4j)**  
  **Open-source graph database**—**GPLv3 licensed**, the foundational core of the Neo4j ecosystem . **Query language**: **Cypher** (openCypher Apache 2.0) . **Features**: property graph model, ACID transactions, traversal-optimized storage. **Limitations vs. Enterprise**: no RBAC, no CDC, no secondaries, no multiple databases, no IP filtering . **Best for**: developers wanting the most widely adopted graph database with open-source licensing—accepting GPLv3 copyleft and Enterprise feature gaps.

- **[TerminusDB](https://github.com/terminusdb/terminusdb)**  
  **Fully open-source (Apache 2.0) document graph database**—combines **schema-enforced JSON documents** with typed RDF triples under the hood . **Git-for-data**: branch, merge, diff, reset, time-travel, push/pull between instances . **Query languages**: **WOQL** (Datalog-based), **GraphQL**, and HTTP document API . **ACID transactions** on immutable storage; ~**13 bytes per triple** in memory on large datasets . **Best for**: teams wanting document-store convenience with graph traversal power and Git-like version control—accepting a smaller ecosystem than Neo4j.

- **[FlureeDB](https://github.com/fluree/db)**  
  **Source-available (BSL 1.1) graph database**—**free to use in production including inside your own product**; commercial license required only to offer FlureeDB itself as a hosted database service . **Change date**: each release converts to **Apache 2.0 on its fourth anniversary** . **Deployment**: single binary or Docker—on-prem, air-gapped, or AWS/Azure/GCP with S3+DynamoDB for HA production . **Hosted**: Fluree AI (serverless, free to start, MCP and API access) . **Best for**: teams wanting a graph database with production-free BSL licensing and a clear path to Apache 2.0—accepting BSL restrictions on hosted DBaaS offerings.

- **[Memgraph Community Edition](https://github.com/memgraph/memgraph)**  
  **Source-available, free forever**—full **in-memory graph database** with **ACID transactions** and on-disk persistence . **Features**: high-availability replication, **Cypher** query language, stream connectors (Kafka, Pulsar, Redpanda), **vector search**, MAGE algorithm library . **Enterprise** adds unlimited vector indexes, query audit logging, unlimited queries/compute/replicas, and engineering support—priced by memory capacity only . **Best for**: teams wanting high-performance in-memory graph traversal with Cypher—accepting source-available licensing and memory-based pricing.

### Additional Strong Open-Source Options

- **Apache Jena** — Apache 2.0 RDF framework and triple store—**Jena 6.2.0** released July 2026 with GeoSPARQL upgrades and TDB robustness fixes . **Best for**: Java teams building semantic web applications with RDF/SPARQL and OWL reasoning.
- **openCypher** — Apache 2.0 graph query language—the future of Neo4j Cypher via GQL standardization . **Best for**: teams wanting a vendor-neutral graph query language.

**Frameworks for building custom systems**: For **general-purpose property graphs with the widest ecosystem**, **Neo4j Community** provides Cypher and GPLv3 licensing—accepting no RBAC, CDC, or secondaries . For **document + graph with Git-like version control**, **TerminusDB** combines JSON documents, RDF triples, and WOQL under Apache 2.0 . For **production-free BSL licensing with a path to Apache 2.0**, **FlureeDB** runs on-prem or in your cloud . For **in-memory graph with Cypher and vector search**, **Memgraph Community** is free forever . For **semantic web standards with OWL reasoning**, **GraphDB Free** and **Stardog Free** offer free tiers—but **neither is open source**, and both exclude production-critical features like HA and backups . **No open-source project matches Neo4j Aura's managed pause/snapshot/cloning** or **Amazon Neptune's 15 read replicas with 99.99% availability** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Free" does not mean open source**: **Stardog Free** is **not open source**—renewable 1-year license, excludes HA, caching, backups, LDAP, and support . **GraphDB Free** is **commercial & free to use** (proprietary), limited to two concurrent queries . **TigerGraph Community Edition** is free and production-eligible but **not licensed as open source** . Verify licensing before embedding any of these in a product.
- **Neo4j Community lacks Enterprise features**: No RBAC, no CDC, no read replicas, no multiple databases, no IP filtering . AuraDB adds these at **$0.09–$0.20/GB RAM/hour** .
- **Amazon Neptune has no built-in OWL reasoner**: Ontology inference must run externally (HermiT, Pellet, ELK) or be pre-materialized—Neptune is **not a full semantic knowledge graph platform** .
- **GraphDB licensing is per-core**: Each cluster node must be licensed separately; concurrent queries equal licensed cores . **From GraphDB 11.0**: must request a license before running .
- **FlureeDB BSL restriction**: Free in production including inside your product—**commercial license required only to offer FlureeDB itself as a hosted database service** . Each release converts to Apache 2.0 after four years.

---

**Made for data architects, knowledge engineers, and developers evaluating knowledge graph and semantic web infrastructure.**  
Let's make graph database choices more open, license-aware, and honestly scoped.
