# RouteLens Pristina

**A multilingual, evidence-first GenAI assistant for transit route reviews in Pristina, built on the GENIE.AI framework.**

Team RouteLens Pristina · Astana IT University (Kazakhstan) · GenAI for Good Challenge: Cities Edition (IEEE HT × UNDP)

> Status: concept and architecture (Phase 1 application). Code will be developed in this repository during the challenge and released under Apache 2.0.

## The problem
Pristina is growing fast, and its bus routes need regular review. The data already exists (route and schedule data, GPS vehicle tracking, traffic monitoring, IoT Hub data and resident feedback), but planners still combine it by hand, system by system. The gap is **evidence synthesis**, not data collection.

## What RouteLens does
1. **Natural-language evidence retrieval** in Albanian, Serbian and English over approved municipal sources.
2. **Evidence summaries with source attribution**: every claim links back to the original record.
3. **Route review flags**: transparent indicators show where a route may no longer match demand. RouteLens flags; it never recommends or changes routes.
4. **Human in the loop**: all outputs are preparatory evidence; planners decide.

## Key design ideas
- **Numbers from code, words from the LLM.** KPIs (punctuality, headway regularity, travel time, traffic delay, complaint volume and themes) are computed deterministically; the LLM only explains and cites them.
- **Evidence cards.** Structured and sensor data become small, versioned, citable text records, so the RAG pipeline can cite tabular data at record level.
- **One multilingual vector space** (bge-m3) so an English question finds an Albanian complaint.
- **Hybrid retrieval** (dense + BM25 + knowledge graph) over ArangoDB with metadata filters for route, stop, zone and time.
- **Trust by default:** mandatory citations, citation verification, abstention, confidence score, trilingual evaluation set.

## Architecture
![RouteLens architecture](docs/RouteLens_architecture.png)

| Layer | Components | Origin |
|---|---|---|
| Data pipelines | Source connectors, PII filter, analytics store, indicator & flag engine, evidence card builder | New |
| Ingestion & indexing | Dataprep (transit taxonomy, metadata), TEI embedding (bge-m3) | Customised GENIE.AI |
| Storage | ArangoDB (vectors, documents, graph), Redis, Document Repository + ClamAV | Native GENIE.AI |
| AI orchestration | ChatQnA (evidence-only prompt, citations, abstention), vLLM open LLM | Customised GENIE.AI |
| | Hybrid retriever, TEI reranker, translation service | Native GENIE.AI |
| | Citation verifier | New |
| Application & security | Vue web app (+ citation panel, flags view), report exporter | Customised / New |
| | NGINX, Kong, Backend, Keycloak, OpenTelemetry + Grafana | Native GENIE.AI |

## Roadmap
| Phase | Deliverables |
|---|---|
| Use Case Sprint | Data inventory with the Municipality; GENIE.AI deployment (Docker Compose); connectors for routes/schedules and complaints; first trilingual test questions |
| Prototyping | GPS and traffic connectors; evidence cards; flag engine; citation UI; evaluation harness; prototype on anonymised data |
| Pilot | Weekly use by planners; feedback loop; Kubernetes deployment; documentation and handover |

## Team
- **Batyrkhan Zeilbekov** — Project Lead, QA Engineer
- **Kakimzhan Zhangeldinov** — AI Engineer, Data Engineer

## License
Apache License 2.0
