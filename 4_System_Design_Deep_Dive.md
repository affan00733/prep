# 🏗️ SYSTEM DESIGN DEEP-DIVE — KOS AI Trial Day
### How to build **every** one of your projects "for real" (at production scale)
### Companion to the Master Prep Guide · Goal: answer "walk me through how you'd build this for real, for lots of users" for anything on your CV

> **About this version:** this doc is the most technical one, so read the **plain-language glossary just below first** — it decodes the recurring jargon (cloud-service names, reliability terms, etc.). After that, the per-project sections will make sense. Each project has **(A)** a written walkthrough and **(B)** a simple boxes-and-arrows diagram you can redraw on a whiteboard. Read (A) to understand; memorize (B) to reproduce.

> ### 📖 PLAIN-LANGUAGE GLOSSARY FOR THIS DOC (read once)
> **The big idea — "system design"** = planning how all the software pieces fit together so the product works fast and reliably for many users. Think of it as designing the plumbing, not the AI model itself.
>
> **The 9-step recipe (in plain words):** for any "design a system" question, walk these: **1. What must it do, and how well?** (how fast must it answer — "latency"; how many requests per second — "throughput"; can it ever be down — "availability"). **2. Get the data in** ("ingestion"). **3. Process it** (clean it, turn it into useful inputs — "features"). **4. Run the model** ("serving"). **5. Store things.** **6. Survive failures.** **7. Watch it** ("observability"). **8. Keep it private & legal** ("security/compliance"). **9. Keep costs down."**
>
> **Reliability words:** **SLO / SLA** = a promised target (e.g., "answers in under 100 ms 99% of the time"). **p50 / p99** = the typical case (p50 = half are faster) and the near-worst case (p99 = 99% are faster). **multi-AZ / multi-region** = run copies in multiple data centers / multiple parts of the world so one failure doesn't take you down. **retry / circuit breaker** = automatically try again / stop hammering a broken part. **dead-letter queue (DLQ)** = a "failed items" bin to deal with later instead of losing them. **graceful degradation** = if part breaks, the rest still works (e.g., the alarm still fires if the cloud is down). **RTO / RPO** = how fast you recover after an outage / how much recent data you might lose. **exactly-once** = each piece of data is processed once, never dropped or doubled.
>
> **Data-plumbing words:** **stream vs. batch** = handle data live as it arrives vs. in big scheduled chunks. **queue / message broker (Kafka, Pub/Sub, Kinesis)** = a holding line that smooths out bursts of data between parts. **feature store** = a shared place for the model's inputs, kept identical for training and live use (so the model isn't surprised). **train/serve parity** = the inputs look the same in practice as in training. **data lake / warehouse (BigQuery, S3, GCS)** = cheap big storage / organized query-friendly storage. **vector database (pgvector, Milvus, Pinecone)** = storage that finds "things similar in meaning," used for search and RAG. **PostGIS** = a database good at map/location questions. **Redis** = super-fast short-term storage. **medallion (bronze/silver/gold)** = raw data → cleaned data → report-ready data.
>
> **Running-models words:** **on-device vs. cloud** = runs on the watch/phone vs. on big servers. **autoscaling / scale-to-zero** = add servers when busy / use zero when idle (saves money). **GPU / CPU** = the powerful chips for AI / normal chips. **quantization** = shrink a model to run on small hardware. **vLLM / Triton / TF-Serving** = tools that run AI models efficiently. **LoRA adapter** = a tiny per-user/per-task add-on to a shared model. **ONNX / TFLite / CoreML** = formats/tools for running models on phones. **OTA update** = pushing a new model to devices remotely.
>
> **Watching & rules words:** **observability (metrics/logs/traces)** = numbers, event records, and step-by-step request tracking that tell you what the system is doing. **drift** = the model quietly getting worse as real data changes. **KS test / PSI** = simple checks for "has the incoming data changed?" **HIPAA** = health-data privacy law. **SOC 2** = a security-standards checklist. **FDA SaMD / PCCP / GMLP** = the FDA regulates medical software (SaMD); a PCCP is a pre-approved plan for future model updates; GMLP is the FDA's medical-AI best-practices list. **21 CFR Part 11** = the FDA rule requiring trustworthy electronic records and signatures. **encryption / IAM / VPC** = scramble data so others can't read it / control who can access what / a private network walled off from the public internet.
>
> **Medical-imaging words (Mayo project):** **DICOM** = the standard file format for medical scans. **PACS / VNA** = the hospital system that stores and serves scans. **de-identification** = removing the patient's name/details so data is anonymous. **shadow mode** = running the model silently next to doctors (not acting on it) to check it before trusting it.

---

## 📑 Contents
- [§0 — How to run a system-design answer](#s0)
- [§1 — Argus platform (the KOS product itself)](#argus) ⭐ *lead with this*
- [§2 — Sourceable: real-time global crisis-mapping](#sourceable)
- [§3 — MSCI: GenAI document-extraction pipeline](#msci-genai)
- [§4 — UMD CLIP Lab: multimodal RAG / LVLM summarization](#clip)
- [§5 — Georgia Tech / Mayo Clinic: clinical medical-imaging ML](#mayo)
- [§6 — UNet/DDPM diffusion: on-device generative model](#diffusion)
- [§7 — ChartDesign: serving LoRA-fine-tuned LLMs at scale](#chartdesign)
- [§8 — ARIA: multi-agent LLM orchestration](#aria)
- [§9 — CSSI: large-scale streaming anomaly detection](#cssi)
- [§10 — Nomura: production observability / monitoring (ELK)](#nomura)
- [§11 — MSCI Green CapEx: ESG/financial data pipeline](#esg)
- [§12 — Earlier roles: classic 3-tier enterprise web](#three-tier)
- [Appendix — numbers to memorize · learning resources · honest caveats](#appendix)

---

<a name="s0"></a>
> **§13 — ⭐ AWS RE-DERIVATION** (KOS runs on AWS): mapping table + Argus + MSCI + the KOS nightly-retrain answer + every project in AWS. Jump to it for the trial.

## §0 — How to run a system-design answer (say this rhythm out loud)
1. **Restate + scope** ("So we're building X for N users with a p99 latency target of T — let me confirm the requirements"). Always start with **non-functional requirements**: latency SLO (p50/p99), throughput (QPS/events-per-sec), availability (e.g., 99.9% = ~43 min/month downtime), consistency (strong vs eventual), data volume.
2. **Draw the boxes** (ingestion → processing → serving → storage), then add reliability/observability/security as cross-cutting layers.
3. **Name concrete services**, not "a database" — "PostGIS with GiST indexes," "S3 + Kinesis + Managed Flink," "SageMaker real-time endpoint," "vLLM with PagedAttention." (KOS is on AWS — see §13.)
4. **Quantify** with your real numbers (99.98% cost cut, 2h→15m, 150→90 ms, 126k posts, 10M records).
5. **State the tradeoff and the threshold that flips it** ("pgvector until ~50–100M vectors, then Milvus"). This is the single biggest top-1% signal.
6. **Close with failure modes + cost** — junior candidates stop at the happy path; seniors talk DR (RTO/RPO), DLQs, graceful degradation, and the cost lever.

---

<a name="argus"></a>
## §1 — ARGUS PLATFORM (the KOS product) ⭐ LEAD WITH THIS

> **⚠️ KOS RUNS ON AWS.** This section is written cloud-neutral/GCP-flavored for the concepts. For the trial, use the **fully AWS-re-derived Argus design in §13** (mapping table + per-box "why this not the alternative" + confirmed-vs-recommended flags). Read §13 *with* this section.

### (A) Full walkthrough
**Problem & requirements.** Argus is a non-invasive continuous glucose monitor: a wrist wearable acquires multi-wavelength PPG, runs on-device DSP + a TinyML model to estimate glucose and fire **hypoglycemia alerts**, syncs over BLE to a phone, and pushes to a HIPAA cloud that does per-user calibration, training, federated personalization, OTA model updates under FDA change-control, and drift monitoring — at a scale of **millions of devices**. The non-functional requirements are unusual and worth stating explicitly: the **on-device hypo alert is safety-critical and must work offline** (you cannot make a low-glucose alarm depend on a cloud round-trip or connectivity), so inference lives on the device; the alert path should favor **recall over precision** (a missed severe hypo is far worse than a false alarm); cloud ingestion must be **exactly-once** at millions-of-devices scale; and the whole thing is **HIPAA-regulated** with an FDA SaMD pathway. Accuracy is *not* described as plain accuracy — it's **MARD plus Clarke Error Grid zone tracking** (Zone A = clinically accurate within ±20%, A+B = acceptable, Zone D = dangerous missed hypo/hyper); ISO 15197 expects ~99% of values in zones A+B.

**Edge architecture.** Multi-wavelength PPG (multiple optical channels spanning visible→near-IR, because single-wavelength PPG can't disambiguate glucose from water/fat/hemoglobin absorption) → on-MCU signal processing: bandpass filter (~0.5–8 Hz), accelerometer-referenced motion-artifact removal, signal-quality-index gating, windowing → a **quantized TinyML model** (INT8, via ONNX Runtime Mobile / LiteRT, or bare-metal on the MCU) produces a glucose estimate and drives local hypo alerting. The hardware is a **dual-MCU** design: a low-power application MCU (Nordic **nRF52/nRF53** or **STM32**) owns sensing/DSP/inference, and a connectivity SoC owns **BLE** + OTA. Firmware uses **dual-bank flash** (nRF DFU dual-bank / STM32 dual-bank / MCUboot A/B slots) so an OTA writes to the inactive bank, boots it "probationary," and rolls back automatically if it fails to self-validate. **BLE sync uses store-and-forward**: readings buffer in on-device flash when the phone is absent and forward (signed, idempotent) on reconnect.

**Cloud architecture.** BLE → companion app (React Native / Swift / Kotlin) → **IoT Core / Pub-Sub** ingestion → streaming processing (**Dataflow/Flink**, exactly-once via checkpoints + offsets) → **feature store** (Vertex AI Feature Store / Feast) for train/serve parity → **model registry** → per-user **calibration models** + global training (Vertex AI) → results back to app + caregiver dashboards. Build it on a HIPAA-eligible stack — **Google Cloud Healthcare API** (FHIR for clinical data, Pub/Sub eventing, BigQuery export, de-identification, CMEK) or AWS/Azure equivalents — under a signed **BAA** (mandatory before any PHI touches the cloud). **Federated learning** personalizes per-user without raw PPG ever leaving the device (only model updates leave; optionally secure-aggregated/encrypted), which is both a privacy win and a regulatory one.

**Personalization, food-photo, and insights.** Per-user adaptation is either a lightweight **LoRA-style adapter** per user or **personalized federated learning** (a global model plus on-device fine-tuning). The **food-photo→glucose** feature is a VLM (food recognition → portion/carb estimate) feeding a **per-user glycemic-response model** that predicts the post-meal curve — and the honest framing is that the photo gives a noisy carb prior while the personalization comes from the user's own Argus history. The **LLM health-insights** feature is a **PH-LLM-style adapter** (an MLP mapping sensor features into the LLM's token space) plus **RAG over clinical guidelines** and **safety guardrails** (refuse out-of-scope medical advice, require citations, human-in-the-loop for clinical claims).

**Scaling, failure, observability, security, cost.** Scale by partitioning ingestion by device/user; Pub/Sub + Dataflow autoscale; federated learning pushes compute to the edge and cuts data-transfer; serving autoscales with scale-to-zero for batch retraining. Failure handling: store-and-forward survives connectivity loss; ingestion is idempotent/exactly-once; multi-region cloud gives RTO minutes / RPO≈0; OTA has rollback; and crucially the **hypo alert works offline** independent of cloud. Observability is dominated by **Clarke Error Grid zone tracking** (alert if Zone A% falls or Zone D% rises), MARD trending per cohort, KS-test feature drift on the PPG stream, per-user calibration drift, and sensor QC, on top of standard infra metrics. Security/compliance: BAA + CMEK + VPC Service Controls + least-privilege IAM; an **FDA SaMD** pathway (likely **De Novo** for a novel non-invasive CGM with no predicate, then **510(k)** for follow-ons) governed by a **Predetermined Change Control Plan (PCCP)** — FDA's final guidance (Dec 4, 2024; docket FDA-2024-D-2338) lets you pre-authorize specific model updates without a new submission — and the **10 GMLP principles**; 21 CFR Part 11 audit trails throughout. Cost levers: on-device inference cuts cloud serving cost, federated learning cuts storage/transfer, scale-to-zero retraining, tiered telemetry storage.

**Tradeoffs (and the honest caveat).** On-device vs cloud inference (privacy/latency/offline vs model size/updatability) — Argus *must* do safety-critical alerting on-device. Centralized vs federated training (federated wins on privacy/compliance, costs convergence + communication overhead). PCCP scope (broad flexibility vs regulatory risk — FDA wants it "focused, risk-based, evidence-based"). And be honest in the room: **non-invasive PPG glucose is an unsolved research problem**; accuracy degrades most in the hypoglycemic range (exactly where Zone D risk lives), whereas commercial *minimally-invasive* CGMs are now single-digit MARD (Dexcom G7 ~8.2%). Frame Argus's bar against that reality — it signals clinical maturity rather than naïveté.

**Why lead with this:** it touches all five trial pillars at once (signal processing, edge ML, system design, multimodal/LLM, medical-device stats) and proves you understand KOS's actual product, not a generic app.

### (B) ASCII diagram
```
┌──────────────── ARGUS WRIST DEVICE (dual-MCU) ────────────────┐
│ Multi-λ PPG + accelerometer + skin-temp                       │
│   │  (app MCU: nRF52/nRF53 or STM32)                          │
│   ▼                                                           │
│ DSP: bandpass 0.5–8 Hz → accel-ref motion removal → SQI gate  │
│   ▼                                                           │
│ Windowing (8s, overlap) → TinyML INT8 model (ORT/LiteRT)      │
│   ▼                                                           │
│ glucose estimate + ON-DEVICE HYPO ALERT  (works OFFLINE)      │
│   ▼  connectivity SoC: BLE + dual-bank signed OTA (rollback)  │
└───────┬────────────────────────────────────────────────────────┘
        │ BLE (store-and-forward buffer in flash when offline)
        ▼
┌──────────── COMPANION APP (RN / Swift / Kotlin) ──────────────┐
│ cache · UI · caregiver share · routine insight (small model)  │
└───────┬────────────────────────────────────────────────────────┘
        │ TLS → HIPAA cloud (BAA, KMS, VPC+PrivateLink)
        ▼
┌──────────────── HIPAA CLOUD (AWS — full AWS version in §13) ───┐
│ IoT Core ──ingest──► Kinesis ──► Managed Flink (exactly-once) │
│        ▼                                                      │
│ Feature store (train/serve parity)                            │
│        ▼                         ▼                            │
│ Global model training      Per-user calibration / LoRA adapter│
│        ▼                                                      │
│ Model registry ──► OTA (canary/staged) under FDA PCCP + GMLP  │
│        ▼                                                      │
│ Storage: hot ElastiCache · warm Timestream · cold S3 (AWS)    │
│        ▼                                                      │
│ ┌── Food-photo→glucose: VLM food ID → carbs → per-user PPGR ─┐│
│ └── LLM insights: PH-LLM adapter + RAG(guidelines) + guards ─┘│
│        ▼                                                      │
│ Monitoring: Clarke-grid zones, MARD, KS-drift → retrain       │
│ Privacy: federated learning (updates only), 21 CFR Part 11    │
└─────────────────────────────────────────────────────────────────┘
   THRESHOLDS: p99<100ms + flaky link → on-device, not cloud.
   PHI leaves device → BAA+KMS+PrivateLink mandatory.
   Clarke Zone C/D/E rising → HALT OTA rollout, trigger retrain.
```

---

<a name="sourceable"></a>
## §2 — SOURCEABLE: real-time global crisis-mapping (1,500+ users, 52+ countries)

### (A) Full walkthrough
**Problem & requirements.** A live map where field users and analysts see incident pins update in real time, receive geofenced push alerts, and chat with a Dialogflow assistant. Non-functional requirements: real-time push p95 end-to-end < 1–2 s; map tile/query p95 < 300 ms; 99.9% availability; eventual consistency is fine for map state (last-write-wins per incident) but updates to a single incident should be **ordered**; and because users span 52 countries, **regional latency** matters, which pushes you toward multi-region edge presence.

**Architecture.** React web + React Native mobile clients hold a **WebSocket** (Socket.IO) connection to a Node.js gateway tier running in Docker on **Kubernetes** (GKE/EKS). WebSockets are long-lived and stateful, so the key design decision is horizontal fan-out: use a **Redis Pub/Sub backplane** (the Socket.IO Redis adapter) so any gateway pod can broadcast to clients connected to any other pod — this is what lets `io.to(room).emit()` work across instances without requiring sticky sessions for message routing. Use sticky sessions only for the initial handshake, and externalize connection/room state to Redis so a reconnecting client can land on any pod. Incident writes go through a Node API to **PostGIS** (PostgreSQL + spatial extension) with **GiST spatial indexes** and bounding-box / `ST_DWithin` queries; serialize geometry to GeoJSON in the database (`ST_AsGeoJSON`) rather than in app code. Map tiles (vector or raster) are served by a tile server (Tegola/Martin) behind a **CDN** (CloudFront/Cloud CDN) to absorb read load. Offline users get **push fan-out via FCM (Android/web) and APNs (iOS)**, driven off a **message queue** (Kafka or Cloud Pub/Sub) so the write API never blocks on device push. Dialogflow handles natural-language queries through a webhook to the Node backend.

**Data model.** An `incidents` table with `geometry(Point, 4326)`, category, severity, status, `updated_at`, and a `geohash` column; a GiST index on the geometry plus a B-tree on `(status, updated_at)`. The geohash enables cheap server-side clustering at low zoom levels. Ephemeral "who is subscribed to which viewport/room" state lives in Redis, not Postgres.

**Scaling.** The WebSocket gateway scales on connection count via the K8s HPA — a single tuned Node process can hold tens of thousands of idle sockets, so the component that must scale predictably is the **Redis backplane** (Redis Cluster/sharding for fan-out volume). PostGIS scales reads via replicas and by partitioning incidents by region/time; the CDN absorbs tile reads; push fan-out parallelizes through the queue with worker pools.

**Failure/DR.** Multi-AZ node pools, and multi-region active-active gateways behind geo-DNS (latency routing) for the 52-country footprint. Clients auto-reconnect with exponential backoff + jitter and **resubscribe on reconnect**; missed-message recovery uses a "since-timestamp" replay from a Redis Stream or the DB rather than ephemeral Pub/Sub (which silently drops messages for disconnected subscribers — a classic trap). A DLQ catches failed FCM/APNs sends; a circuit breaker wraps the Dialogflow webhook. Target RTO < 15 min (regional failover), RPO≈0 for incidents (synchronous DB commit), best-effort for transient socket state.

**Observability, security, cost.** Prometheus/Grafana track connection counts, broadcast latency, and Redis pub/sub lag; structured logs go to ELK; OpenTelemetry traces span client→gateway→DB→push; alert on socket churn, reconnection storms, and push error rates. Security: TLS/WSS everywhere, JWT auth on the WebSocket handshake plus rate limiting, per-incident RBAC, PII minimization on field reports, encryption at rest on PostGIS. Cost: the CDN offloads tile egress, the gateway autoscales down off-peak, Redis is right-sized, and stateless workers run on spot nodes.

**Tradeoffs.** The central one is **sticky sessions vs a pub/sub backplane**: sticky sessions alone break pod rebalancing and rolling deploys, so you use shared state + a backplane and reserve stickiness for the handshake only. **Self-managed WebSockets vs managed** (Ably/Pusher/AWS AppSync): managed cuts operational burden but costs more and reduces control — the threshold is team size and ops appetite. **PostGIS vs a dedicated geo service**: PostGIS is plenty until spatial write volume forces sharding (Citus).

**Maps to Argus.** The real-time fan-out + reconnection pattern is exactly how live glucose streams to the companion app and caregiver dashboards; geofenced push maps directly to hypoglycemia-alert delivery via FCM/APNs; store-and-forward on reconnect mirrors the device's offline buffering.

### (B) ASCII diagram
```
[React / React Native clients, 52+ countries]
        │  WebSocket (WSS), geo-DNS latency routing
        ▼
[Ingress + sticky handshake] ─► [Node WS gateway pods on K8s] ──┐
        │                              ▲   HPA on connections    │
        │ writes                       │                         │
        ▼                              │ broadcast               │
[Node REST API] ─► [PostGIS + GiST]    └──[Redis Pub/Sub backplane]
        │              (geometry,                 ▲
        │               geohash)                  │ since-ts replay
        ▼                                         │ (Redis Stream)
[Kafka / Pub-Sub] ─► [push workers] ─► [FCM / APNs]
        │
        ▼
[CDN] ◄── [tile server (Tegola/Martin)] ◄── [PostGIS]
[Dialogflow] ──webhook──► [Node backend]

FAILURE: client auto-reconnect + resubscribe; DLQ on push;
circuit-breaker on Dialogflow. DR: multi-AZ + multi-region active-active.
```

---

<a name="msci-genai"></a>
## §3 — MSCI: GenAI document-extraction pipeline (100k+ reports; ONNX <100 ms; cost $10→$0.002/1k, −99.98%)

> **AWS version in §13(C).** Original below is GCP; for the trial use the AWS re-derivation (S3 + EventBridge/SQS + Fargate + Textract + Athena).

### (A) Full walkthrough
**Problem & requirements.** Extract structured fields from 100k+ financial PDFs, batch plus near-real-time. Non-functional requirements: per-document inference p95 < 100 ms (achieved via ONNX quantization); throughput of 100k+ docs per run; minimized cost per 1k docs; correctness gated by a human-in-the-loop; and **idempotent reprocessing** (a re-run must not double-write).

**Architecture.** Documents land in **Cloud Storage (GCS)**; an object-finalize event publishes to **Pub/Sub**; **Dataflow (Apache Beam)** runs the scalable ingest/parse/normalize pipeline (autoscaling, exactly-once); **Document AI** performs OCR/layout parsing; the extraction/classification model runs **ONNX-quantized** on **Cloud Run** (autoscale-to-zero between batches) or a **Vertex AI** endpoint; results land in **BigQuery** for analytics and serving. Low-confidence extractions route to a **human-in-the-loop** review queue (Cloud Tasks → reviewer UI), and verified corrections feed back as labels. Orchestration is **Vertex AI Pipelines** (Kubeflow, triggered by a Cloud Run subscriber to a Pub/Sub topic); infrastructure is **Terraform**. The headline cost reduction ($10→$0.002 per 1k, −99.98%) came from two moves: replacing per-document model training with **prompt engineering**, and serving a **quantized ONNX** model on scale-to-zero compute so you pay only during bursts.

**Data model.** A medallion layering in BigQuery: **bronze** (raw GCS + Document AI JSON) → **silver** (normalized fields + confidence scores) → **gold** (validated, business-ready), each record keyed by a **document hash** for idempotency and lineage.

**Scaling.** Dataflow's horizontal autoscaling scales workers sublinearly with backlog (a job with twice the work uses fewer than twice the workers); Cloud Run scales per-request and to zero (the cost driver); Pub/Sub buffers spikes; BigQuery is serverless. This combination is what lets a 100k-doc run finish without standing up a fixed fleet.

**Failure/DR.** Pub/Sub dead-letter topics plus retry-with-backoff; Dataflow checkpointing; Cloud Run retries with idempotency keys; dual-region GCS buckets for DR (RPO≈0 on object durability, RTO minutes). Poison-pill documents route to a DLQ for manual triage rather than wedging the pipeline.

**Observability, security, cost.** Cloud Monitoring/Logging for throughput, backlog, and error rate; ML-specific monitoring tracks extraction-confidence distribution drift, field-level accuracy against human corrections, and input schema drift. Security: a **VPC Service Controls** perimeter, **CMEK**, least-privilege service accounts per pipeline step, **Workload Identity Federation** for CI (no long-lived keys), audit logs, SOC2-aligned controls for financial data. Cost: scale-to-zero Cloud Run, INT8/quantized ONNX, BigQuery slot management, Dataflow shuffle right-sizing, and caching deterministic pipeline steps in Vertex Pipelines.

**Tradeoffs.** **Prompt engineering vs fine-tuning**: prompt-only is fast and cheap to iterate but less reliable on niche schemas; you fine-tune/quantize once volume justifies the per-inference savings — that's the exact tradeoff behind the 99.98% number. **Document AI vs custom OCR**: managed accuracy vs cost/control. **Cloud Run vs Vertex endpoints**: scale-to-zero economics vs always-warm low latency (Vertex now also supports scale-to-zero via `min_replica_count=0`, at the cost of multi-second cold starts) — the threshold is steady-state QPS.

**Maps to Argus.** This is the template for Argus's batch model-training and feature pipelines, and for ingesting the clinical-guideline corpus that backs the LLM-insights RAG. The cheap-quantized-inference + human-correction loop is exactly the per-user calibration-feedback pattern.

### (B) ASCII diagram
```
[financial PDFs] ──► [GCS landing] ──object-finalize──► [Pub/Sub]
                                                            │
                                                            ▼
                                          [Dataflow (Beam): parse/normalize]
                                                            │
                                                            ▼
                                               [Document AI: OCR/layout]
                                                            │
                                                            ▼
                          [Cloud Run: ONNX-quantized extractor  <100 ms, scale-to-0]
                                                            │
                          ┌─────────────────────────────────┴───────────────┐
                          ▼                                                  ▼
                 [BigQuery  bronze→silver→gold]                  [low-confidence → Cloud Tasks]
                          │  (keyed by doc hash)                            │ human review
                          ▼                                                  ▼
                 [Looker dashboards]                              [verified labels → BQ retrain]
ORCHESTRATION: Vertex AI Pipelines (KFP). IaC: Terraform.
FAILURE: Pub/Sub DLQ + retry; Dataflow checkpoint; idempotent writes. DR: dual-region GCS.
```

---

<a name="clip"></a>
## §4 — UMD CLIP Lab: multimodal RAG / LVLM crisis-summarization (126k posts; 20+ analysts; 2h→15m)

### (A) Full walkthrough
**Problem & requirements.** Turn 126k multimodal posts into deduplicated, prioritized, summarized briefings. Non-functional requirements: batch turnaround in minutes, not hours (you achieved 2h→15m); high dedup precision (cosine > 0.9 threshold); high summarization throughput; retrieval p95 < 100 ms.

**Architecture.** Ingest → **SentenceTransformer** embeddings → a **vector database** (pgvector for the ~5–50M-vector range; Milvus/Qdrant/Pinecone at larger scale) indexed with **HNSW** (≈98–99% recall at ~9–22 ms p99 for ~1M×1536-dim vectors in published comparisons) or **IVF/IVF_PQ** when memory is constrained. Near-duplicate clustering keys off cosine > 0.9. A **RoBERTa-large** classifier tags priority/urgency. Retrieval plus **cross-encoder reranking** feeds **Mistral-7B** summarization served on **vLLM**, whose **PagedAttention** keeps KV-cache waste under ~4% and whose **continuous batching** keeps the GPU saturated across variable-length requests (the PagedAttention paper reports up to 24× the throughput of HuggingFace Transformers). An **LVLM** extracts facts from images. The pipeline runs as batch jobs with an optional streaming path for live feeds.

**Data model.** `posts(id, text, media_url, embedding vector, priority, cluster_id, ts)`; an HNSW index on the embedding; metadata filters for time/region. Summaries are stored **with provenance** — the source post IDs — so every briefing is auditable.

**Scaling.** Embedding generation parallelizes across GPU workers; vLLM continuous batching keeps the GPU busy under mixed request lengths; the vector index is sharded; cross-encoder reranking runs only on the top-k to bound cost. HNSW supports incremental inserts (no full rebuild), whereas IVF needs periodic re-clustering — a real operational difference. A production gotcha worth mentioning: in Milvus, returning many scalar fields in the query response can sharply drop QPS because of a secondary fetch from object storage, so you return IDs and then hydrate.

**Failure/DR.** Idempotent batch stages with checkpointing; a DLQ for failed media fetches or LVLM calls; vLLM request retries; vector-DB replicas plus snapshots. RTO minutes, RPO ≈ last checkpoint. If the LLM is unavailable, the system degrades gracefully to retrieval-only briefings.

**Observability, security, cost.** Track embedding-distribution drift, dedup cluster sizes, priority-class balance, rerank-score distributions, and summary grounding/hallucination checks, plus GPU utilization and batch fill rate on vLLM. Security: source-data governance, PII scrubbing, access control on briefings, tenant isolation for the 20+ analysts. Cost: tune HNSW (M/ef) against recall, prefer batch over streaming for the 126k backlog (batch is far cheaper; reserve streaming for live feeds), quantize the 7B model, and reuse the KV cache.

**Tradeoffs.** **pgvector vs Milvus/Pinecone**: pgvector is simple, ACID, cheap, and production-ready to ~50–100M vectors; you graduate to a purpose-built/GPU vector DB when HNSW rebuilds or latency start to hurt — that's the threshold. **HNSW vs IVF_PQ**: fast and high-recall but memory-hungry, versus compressed and lossy (~95% recall). **Hybrid search** (dense + BM25) helps with domain terms and proper nouns. **Batch vs streaming** is a cost/latency dial.

**Maps to Argus.** This is essentially the LLM health-insights RAG: embeddings + a vector DB over clinical guidelines, cross-encoder reranking, and a vLLM-served LLM producing grounded, provenance-tracked outputs. The multimodal fusion (image + text) is the same shape as fusing optical + motion + context signals.

### (B) ASCII diagram
```
[126k posts] ─► [SentenceTransformer embeddings] ─dedup cos>0.9─► [vector DB (HNSW)]
      │                                                                  │ top-k
      ▼                                                                  ▼
[LVLM image fact-extract]                                   [cross-encoder rerank]
                                                                         │
                                                                         ▼
                                              [Mistral-7B on vLLM] ─► [RoBERTa-large priority]
                                                                         │ (summaries + provenance IDs)
                                                                         ▼
                                                                 [analyst briefing UI]
SCALE: shard vector index; vLLM continuous batching; rerank top-k only.
FAILURE: degrade to retrieval-only if LLM down; checkpointed batch stages.
TRADEOFF: pgvector → Milvus/Pinecone past ~50–100M vectors.
```

---

<a name="mayo"></a>
## §5 — Georgia Tech / Mayo Clinic: clinical medical-imaging ML (CNN MRI tumor detection, 85%, 1,000 patients; EvaDB GPT-4 vs ONNX, 150→90 ms)

### (A) Full walkthrough
**Problem & requirements.** Detect tumors on MRI and integrate into the clinical workflow with shadow-mode validation. Non-functional requirements: inference p95 < 100–150 ms; **high recall** (a missed tumor is the worst error); full auditability; HIPAA; and an FDA pathway.

**Architecture.** Imaging modalities push studies via **DICOM C-STORE** (DIMSE) or **DICOMweb STOW-RS** to a **PACS/VNA** or a cloud DICOM store; **de-identification** happens before any research/ML use. The ML service pulls pixels via **WADO-RS**, queries via **QIDO-RS**, and writes results back as **DICOM-SR / secondary capture** via STOW-RS. DICOMweb is the right protocol for cloud/AI because it runs over HTTPS/JSON, needs no pre-configured AE associations, and traverses load balancers/CDNs/firewalls. The HIPAA-compliant backend is **Google Cloud Healthcare API (DICOM store)**, **AWS HealthImaging**, or **Azure DICOM service**; viewing is via the **OHIF** viewer, with EHR launch through **SMART-on-FHIR** (a FHIR ImagingStudy reference resolves to WADO-RS). The CNN is served ONNX-quantized (your EvaDB work cut per-image latency 150→90 ms and benchmarked GPT-4 against ONNX vision encoders). New models run in **shadow mode** — silently alongside radiologists — before going live.

**Data model.** The DICOM hierarchy (Patient → Study → Series → Instance) with UIDs; FHIR ImagingStudy resources link to WADO-RS; results are stored as DICOM-SR carrying **model version + confidence** for traceability.

**Scaling.** DICOMweb-over-HTTPS scales through load balancers and CDNs (unlike DIMSE associations); the Cloud Healthcare API scales to thousands of requests per second; GPU inference autoscales; bulk import/export to BigQuery powers analytics.

**Failure/DR.** Multi-AZ/region cloud DICOM; retries on STOW/WADO; a DLQ for failed inferences; study-level idempotency. RTO minutes, RPO≈0 (durable object store). The cardinal rule: **never block the clinical workflow on the AI** — fail open so radiologists are never gated by a model outage.

**Observability, security, compliance.** Monitor image-acquisition drift (scanner/protocol changes), input QC, performance against ground truth, and calibration; maintain **21 CFR Part 11** audit trails (who/what/when, immutable logs, e-signatures). Security: a signed **BAA** before any PHI; CMEK; VPC Service Controls; de-identification. The regulatory path is **FDA SaMD** — most AI diagnostics are Class II via **510(k)** (substantial equivalence to a predicate, no new trial); a novel moderate-risk device with no predicate uses **De Novo** (budget 12+ months); life-threatening/critical-condition use can require **PMA** (multi-year clinical evidence).

**Cost.** Scale-to-zero GPU endpoints for low study volume; quantized models; tiered DICOM storage (hot for recent studies, archive for old).

**Tradeoffs.** **Cloud-managed DICOM vs self-hosted** (dcm4chee/Orthanc both implement STOW/QIDO/WADO-RS): managed is fast and compliant but less controllable. **GPT-4 multimodal vs on-prem ONNX encoders**: GPT-4 is accurate but costly, off-device, and carries PHI-egress risk; ONNX on-prem is fast, private, and cheaper — your EvaDB benchmark is precisely this comparison. **Shadow vs canary rollout**: shadow validates safely with zero clinical risk before any canary.

**Maps to Argus.** This is the regulated-medical-device muscle that Argus needs wholesale: de-identification, audit trails, shadow-mode validation, the FDA SaMD pathway, and HIPAA cloud all transfer directly to Argus's diagnostic claims.

### (B) ASCII diagram
```
[MRI scanner] ──C-STORE / STOW-RS──► [DICOM router] ──► [de-identify]
                                                            │
                                                            ▼
                                          [preprocess ─► CNN inference (GPU, ONNX <90 ms)]
                                                            │  shadow-mode vs radiologist
                                                            ▼  DICOM-SR / SEG (model ver+conf)
                                          [PACS / VNA] ──► [OHIF viewer in EHR via SMART-on-FHIR]
                                                            │
                                                            ▼
                                          [21 CFR Part 11 audit log / version trace]
HIPAA cloud: GCP Healthcare API / AWS HealthImaging / Azure DICOM (BAA, CMEK).
FDA: 510(k) if predicate exists; else De Novo (12+ mo); PMA if life-critical.
RULE: fail OPEN — never gate the radiologist on the model.
```

---

<a name="diffusion"></a>
## §6 — UNet/DDPM diffusion: on-device generative model (low-light restoration, <150 ms mobile GPU, mixed-precision ONNX)

### (A) Full walkthrough
**Problem & requirements.** Real-time low-light image restoration on phones. Non-functional requirements: p95 < 150 ms on a mobile GPU; a small binary; low power; offline operation.

**Architecture.** Train the UNet/DDPM in PyTorch → export to **ONNX** → run via **ONNX Runtime Mobile** with the **NNAPI** (Android) or **CoreML** (iOS) execution providers, or via **TFLite/LiteRT** with GPU/NNAPI/CoreML delegates (the LiteRT runtime is as small as ~300 KB). Optimize with **INT8/FP16 quantization** (INT8 cuts model size up to ~75% and gives 2–4× faster inference with <1% accuracy loss on a well-calibrated model), **graph fusion** (Conv+BN+ReLU), and **pruning**, and run an **operator-coverage check** (`onnxruntime.tools.check_onnx_model_mobile_usability`) before shipping. ORT guidance is to start on CPU/XNNPACK for quantized models and only move to NNAPI/CoreML if CPU misses the target, because **partitioning a model across execution providers degrades performance** — so you validate that the accelerator actually helps. A **CPU/XNNPACK fallback** covers devices missing an operator. New models ship via **OTA**, and **on-device A/B testing** compares variants.

**Data model.** Models are versioned in a registry; a per-device capability profile (chipset, EP support) decides which artifact a device fetches.

**Scaling.** "Scale" here is per-device, not a server fleet: you scale by **tiering model variants to device classes** and by **OTA cohort rollout**. A cloud-inference fallback backstops unsupported devices.

**Failure/DR.** Signed model bundles; rollback to the last-good model if a new one fails its health check (latency/accuracy guardrails); a CPU fallback path; staged OTA rollout with a kill switch.

**Observability, security, cost.** On-device telemetry reports latency, which EP was used, fallback rate, and battery/thermal state; aggregate A/B metrics and crash-free rate per model version. Security: signed/encrypted model artifacts with integrity verification, and **no raw image egress** (privacy by default). Cost: on-device inference is ≈ zero marginal cloud cost — the tradeoff is engineering effort plus update bandwidth.

**Tradeoffs.** **On-device vs cloud**: on-device is private, offline, low-latency, and free to serve, but constrained by operator coverage and device fragmentation; cloud handles any model size and easy updates but adds latency, egress, and (for health data) PHI risk. **INT8 vs FP16**: INT8 is smallest/fastest but carries accuracy risk; FP16 is safer but larger. The threshold is your measured accuracy budget on a calibration set.

**Maps to Argus.** This *is* the core edge-ML blueprint for Argus's on-device PPG inference and TinyML hypoglycemia alerting — the same quantization, execution-provider selection, operator-coverage discipline, CPU fallback, OTA, and on-device A/B testing.

### (B) ASCII diagram
```
[train UNet/DDPM (PyTorch)] ─► [ONNX export] ─► [quantize INT8/FP16 + graph-fuse + prune]
                                                          │  operator-coverage check
                          ┌───────────────────────────────┴───────────────────────────────┐
                          ▼                                                                 ▼
        [Android: ORT/TFLite + NNAPI/GPU delegate]                     [iOS: ORT/TFLite + CoreML]
                          └──────────── on-device inference <150 ms (CPU/XNNPACK fallback) ─┘
                                                          │  signed bundle, OTA staged rollout
                                                          ▼
                                          [on-device A/B + telemetry: latency, EP, fallback%, battery]
ROLLBACK: health-check fails → revert to last-good model.
SCALE: tier model variants by device class; cloud fallback for unsupported devices.
```

---

*(Continued in the next part: §7 ChartDesign, §8 ARIA, §9 CSSI, §10 Nomura, §11 ESG, §12 three-tier, Appendix.)*

---

<a name="chartdesign"></a>
## §7 — CHARTDESIGN: serving LoRA-fine-tuned LLMs at scale (Phi-3/Qwen-3/InternVL2.5 → renderer-agnostic JSON chart specs, 84% attribute accuracy; COLM 2026 lead author)

### (A) Full walkthrough
**Problem & requirements.** Serve one base model plus many task/customer **LoRA adapters** that turn CSV data into schema-valid JSON chart specifications. Non-functional requirements: per-request p95 low; many adapters resident on few GPUs; near-100% JSON-schema validity; high throughput under mixed-adapter load.

**Architecture.** Use **vLLM with `--enable-lora`**: configure `--lora-modules`, tune `max_loras` (max adapters concurrently in GPU memory), set `max_lora_rank` to the largest rank across your adapters (e.g., 64 rather than 256, to save memory; default 16), and size `max_cpu_loras` (the host-memory adapter cache). Adapters load dynamically per request via the runtime `/v1/load_lora_adapter` and `/v1/unload_lora_adapter` endpoints (`VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`, with a LoRAResolver plugin resolving new adapters on first reference), backed by an **LRU CPU cache**. Heterogeneous adapters batch together through **Punica-derived BGMV/SGMV kernels** (SGMV groups requests for the same adapter to raise operational intensity and use Tensor Cores). Strong alternatives: **LoRAX** (Predibase) serves thousands of adapters on one GPU via Dynamic Adapter Loading (just-in-time, non-blocking), Tiered Weight Caching (GPU↔CPU↔disk to avoid OOM), and Continuous Multi-Adapter Batching that keeps latency/throughput nearly constant as concurrent adapters grow; **TGI** (with `grammar`/structured outputs); and **S-LoRA**, whose "Unified Paging" (a generalization of PagedAttention) manages dynamic adapter weights and KV cache in one paged pool, serving up to ~2,000 adapters and improving throughput up to 4× over naïve vLLM LoRA. To guarantee valid output, use **constrained/guided JSON decoding** — vLLM's `guided_json` with the **xgrammar** backend (default; alternatives outlines/lm-format-enforcer/guidance) drives an FSM/grammar that masks invalid tokens at each step so output conforms to the JSON schema — plus **structured-output validation + retry** on the rare failure (xgrammar caches compiled grammars, so for under ~100 unique schemas the per-token overhead is marginal).

**Data model.** An **adapter registry** (`adapter_id → base model, rank, path`); a per-request routing key selects the adapter; a **JSON-schema registry** defines the chart-spec contract.

**Scaling.** Multi-LoRA batching keeps throughput nearly constant as the number of concurrent adapters rises (LoRAX); tiered caching prevents OOM; the KV cache is paged. You scale GPUs horizontally behind a router that pins/affinitizes hot adapters.

**Failure/DR.** An adapter-load failure falls back to the base model; the guided-decoding backend has a fallback (e.g., xgrammar→outlines); schema-invalid output triggers a retry; serving runs multi-replica with health checks.

**Observability, security, cost.** Track per-adapter latency/throughput, cache hit/evict rate, schema-validation pass rate, GPU memory, and batch fill; the 84% attribute-accuracy metric is the offline eval gate. Security: per-tenant adapter isolation, signed adapters, input/output validation, rate limits. Cost: one base model plus many tiny adapters is dramatically cheaper than N full models; scale-to-zero off-peak; quantize the base.

**Tradeoffs.** **vLLM multi-LoRA vs LoRAX vs TGI**: vLLM is open and fast; LoRAX wins when you need thousands of adapters with tiered caching; TGI integrates grammar outputs. **Guided decoding** adds modest per-token overhead but guarantees valid JSON — clearly worth it for renderer-agnostic specs. The threshold for moving from vLLM to S-LoRA/LoRAX is adapter count and how spiky your per-adapter traffic is.

**Maps to Argus.** Per-user calibration "adapters" and a PH-LLM-style health-insights adapter served efficiently from one base model; guided decoding produces safe, schema-valid health outputs.

### (B) ASCII diagram
```
        ┌──── request (adapter_id, CSV) ────┐
        ▼                                    │
[router: select LoRA adapter] ──► [LRU CPU adapter cache (max_cpu_loras)]
        ▼                                    ▲ load/unload at runtime
[vLLM base model + LoRA (BGMV/SGMV kernels)]─┘
   continuous batching · max_loras · max_lora_rank
        ▼
[guided JSON decode (xgrammar FSM masks invalid tokens)]
        ▼
[validate vs JSON schema] ──valid──► [chart spec JSON]
        └──invalid──► [retry / fallback backend]
SCALE: vLLM → S-LoRA/LoRAX past ~hundreds–thousands of adapters (Unified Paging, ~2,000 adapters, up to 4x).
FAILURE: adapter-load fail → base model; decode-backend fallback.
```

---

<a name="aria"></a>
## §8 — ARIA: multi-agent LLM orchestration (10-agent CVE prioritization; Claude + FastAPI + React; NVD/EPSS/CISA KEV; blast-radius; ROI; audit trail)

### (A) Full walkthrough
**Problem & requirements.** Orchestrate 10 specialized agents to ingest threat feeds, map CVEs to assets via natural-language business documents, estimate compliance fines, simulate blast radius through a dependency graph, compute per-CVE ROI, and produce a **replayable audit trail**. Non-functional requirements: correctness and explainability over raw latency; full reproducibility; resilient long-running workflows.

**Architecture.** **LangGraph** models the agent workflow as a typed state graph; a **checkpointer** persists a state snapshot after every super-step, keyed by `thread_id`/conversation, to **Redis** (fast, ~1–2 ms added latency per checkpoint) or **PostgreSQL** (durable, ~20–50 ms per checkpoint, multi-instance plus long-term audit history). A **FastAPI** async backend (made stateless for multi-instance scale — global state in Postgres, transient UI state in Redis queues) fronts a **React** UI. A **Neo4j** graph database stores the asset/dependency graph for blast-radius traversal. Tool-calling agents fetch **NVD/EPSS/CISA KEV**; **task queues** (Celery/Cloud Tasks) fan out agent work. The replayable audit log comes from LangGraph's per-super-step checkpoints, which also enable time-travel/replay and forking the graph state at any checkpoint.

**Data model.** Keep the state schema lean — accumulator fields (`Annotated[list, add]`) for findings/messages, overwrite for current state, and stay under ~10 KB per checkpoint (a bloated 180 KB state pushed Postgres writes to ~400 ms and became the bottleneck). The dependency graph lives in Neo4j; CVE/asset/fine records live in Postgres.

**Scaling.** Stateless FastAPI replicas sit behind a load balancer with shared state in Redis/Postgres; the task queue fans out agent work; Neo4j read replicas serve graph queries; concurrency comes from async plus super-step batching. Because independent agents run in parallel, total latency is roughly the **longest** agent step, not the sum.

**Failure/DR.** Checkpointing gives fault tolerance — resume from the last successful super-step; pending-writes semantics preserve the outputs of completed nodes so successful nodes aren't re-run; a custom `RetryPostgresSaver` adds retry logic; a DLQ catches failed tool calls; circuit breakers wrap external feeds. RTO minutes, RPO ≈ last checkpoint.

**Observability, security, compliance.** LangSmith tracing per step; per-agent latency/cost/token usage; tool-call success rates; the audit trail doubles as both observability and compliance evidence. Security: per-tenant isolation, secrets in a Secret Manager, an immutable replayable audit log (maps to SOC2 evidence), and RBAC on any remediation action.

**Cost.** Cache deterministic tool results; keep state lean; right-size model calls (cheaper models for sub-agents, the strong model only where needed); batch the fan-out.

**Tradeoffs.** **Redis vs Postgres checkpointer**: speed vs durability + audit — for a regulated audit trail you usually pick Postgres. **LangGraph vs CrewAI/AutoGen**: LangGraph's explicit typed state plus checkpointing wins for replayable, regulated workflows. **MemorySaver** is fine only for single-request, non-resumable flows (state is lost on process restart) — the threshold is whether you need durability/replay at all.

**Maps to Argus.** Orchestration plus a replayable audit trail is exactly what a regulated health-insights agent needs — an LLM agent that calls tools over user data and clinical guidelines, with stateful persistence and safety gating that a regulator can inspect.

### (B) ASCII diagram
```
[NVD / EPSS / CISA KEV] ──scheduled ETL──► [store]
        │
[React UI] ─► [FastAPI async API] ─► [LangGraph orchestrator: 10 agents, reflection loops]
                                          │
              ┌───────────────┬───────────┼───────────────┬────────────────┐
              ▼               ▼           ▼               ▼                ▼
        [Claude tool-calls] [Neo4j blast-radius] [fine est.] [ROI calc] [asset-map from NL docs]
                                          │
                                          ▼
                  [checkpointer: Redis (fast) / Postgres (durable, audit)]
                                          │  per-super-step snapshot → replay / time-travel
                                          ▼
                              [immutable audit log → SOC2 evidence]
SCALE: stateless FastAPI replicas; task-queue fan-out; parallel agents → latency ≈ longest step.
FAILURE: resume from last super-step; pending-writes skip completed nodes; DLQ on tool calls.
```

---

<a name="cssi"></a>
## §9 — CSSI: large-scale streaming anomaly detection (FAA, 10M+ aviation-weather records, 90%+ recall; FAA-compliant ETL + REST; dashboards)

### (A) Full walkthrough
**Problem & requirements.** Detect anomalies on 10M+ records in motion with ≥90% recall, FAA-compliant ETL, and compliance dashboards. Non-functional requirements: low end-to-end latency; **exactly-once** processing; replayability; and a recall-favoring threshold (a missed hazardous pattern is worse than a false positive).

**Architecture.** Use the **Kappa architecture**: ingest to **Kafka** (or **Kinesis**) as the immutable append-only log and source of truth; **Flink** (or Kafka Streams / Spark Structured Streaming) computes windowed features with event-time, watermarks, and checkpointing for **exactly-once**; the anomaly model serves via **Triton/TF-Serving**. Reprocessing and backfill simply **replay the log** with new logic — no separate batch layer. Time-series results land in **Cassandra** or **Amazon Timestream**; a **feature store** (Vertex AI Feature Store/Feast) guarantees train/serve parity and kills training-serving skew. REST APIs expose results; dashboards live in **Grafana/Kibana**.

**Data model.** The append-only event log in Kafka is partitioned by sensor/region with long retention (so the log *is* the history store); features live in the feature store; anomalies and scores land in the time-series DB keyed by (entity, window).

**Scaling.** Kafka partitions scale ingest; Flink parallelism and keyed state scale the windowed compute; Cassandra/Timestream scale writes horizontally; the model server autoscales. Note that Kafka doesn't love dynamic bursty workloads, so you provision/partition for peak and add a buffer.

**Failure/DR.** Flink checkpoints plus Kafka offsets give exactly-once and replay; a DLQ catches poison records; multi-AZ Kafka (replication factor ≥ 3); cross-region replication for DR. RTO minutes, RPO≈0 via log replay.

**Observability + drift.** Consumer lag, watermark skew, and checkpoint duration on the infra side; on the ML side, a **Kolmogorov–Smirnov (KS) test** on feature distributions for drift, recall/precision tracked against labeled anomalies, and automated threshold tuning.

**Security/compliance.** FAA-compliant ETL with lineage; encryption in transit and at rest; an audit of data transformations; access control on the REST APIs.

**Cost.** A single stream code path (Kappa) eliminates the dual-pipeline maintenance and reconciliation overhead of Lambda; tier time-series retention; autoscale Flink; compress Kafka topics.

**Tradeoffs.** **Kappa vs Lambda**: Kappa is one path with replay and is simpler (Jay Kreps's "Questioning the Lambda Architecture"); Lambda forces you to write and maintain the same business logic twice with painful reconciliation — Kappa is preferred now that Flink handles stateful/event-time/watermarking, and you keep Lambda only for petabyte-scale historical backfills. **Kafka Streams vs Flink**: embedded and simpler vs richer windowing/state. **Cassandra vs Timestream**: write-scale with tunable consistency vs managed simplicity.

**Maps to Argus.** This is the streaming-ingestion plus drift-detection backbone for millions of devices' PPG/glucose telemetry — KS-test drift monitoring and exactly-once guarantees on the live stream.

### (B) ASCII diagram
```
[10M+ records] ─► [Kafka log (partitioned, long retention = source of truth)]
                          │
                          ▼
              [Flink: event-time windows + watermarks + checkpoints (exactly-once)]
                          │
                          ▼
              [anomaly model serving (Triton / TF-Serving)]
                          │
              ┌───────────┴───────────────┐
              ▼                            ▼
   [Cassandra / Timestream]      [Grafana / Kibana dashboards + REST API]
DRIFT: KS-test on feature distributions → retrain/threshold-tune.
BACKFILL: replay the Kafka log with new logic (Kappa — no separate batch layer).
FAILURE: Flink checkpoints + Kafka offsets = exactly-once; DLQ for poison records.
```

---

<a name="nomura"></a>
## §10 — NOMURA: production observability / monitoring (ELK monitoring for equities trading-data irregularities; incident resolution −40%)

### (A) Full walkthrough
**Problem & requirements.** Real-time monitoring of equities trading data to catch irregularities and cut MTTR (you achieved −40%). Non-functional requirements: high-volume ingest; sub-second queries on recent data; long retention at low cost; and reliable alerting.

**Architecture.** **Beats/Logstash** ingest trading logs/metrics → **Elasticsearch** organized into **hot-warm-cold-frozen** tiers → **Kibana** for dashboards and alerting. **Index Lifecycle Management (ILM)** is the heart of it: roll the hot index over at a size/age/doc threshold (e.g., 50 GB; keep primaries+replicas on NVMe hot nodes), then force-merge to one segment per shard, shrink, and migrate to warm (cheaper SSD) after ~7 days, to cold (searchable snapshots) after ~30, and delete after ~90 — the standard Elastic guidance is that this cuts storage cost 60–80% while keeping sub-second query latency on recent data. Anomaly detection uses ES ML/alerting rules; **cross-cluster replication** provides DR.

**Data model.** Time-based **data streams** with a `_tier_preference` (cold set to `data_cold,data_warm,data_hot` so shards never go unallocated); shard count sized to data volume and reduced via shrink in the warm tier (the target shard count must divide evenly into the source); field mappings tuned for trading data; one ILM policy per data stream.

**Scaling.** Separate hot/warm/cold node roles isolate hardware (production clusters keep hot and warm physically separate); scale hot nodes for write and recent-query throughput; rollover prevents oversized shards; cross-cluster search federates across clusters. ILM polls every ~10 minutes by default (`indices.lifecycle.poll_interval`).

**Failure/DR.** Replica shards per index; multi-AZ; **cross-cluster replication** to a DR cluster; snapshot lifecycle management (SLM) to S3/GCS. RTO minutes (failover to the replica cluster), RPO ≈ last snapshot / CCR lag.

**Observability.** The system *is* observability, so you meta-monitor cluster health (heap, JVM GC, shard counts, indexing/search latency) and alert on ingestion lag and rule failures.

**Security/compliance.** Role-based access with field/document-level security; TLS; audit logging; financial-data retention compliance; encrypted snapshots.

**Cost.** Hot-warm-cold tiering plus searchable snapshots plus ILM deletion is the central cost lever; force-merge reduces heap pressure.

**Tradeoffs.** **Self-managed ELK vs Elastic Cloud**: control and cost vs ops offload. **More shards vs fewer**: parallelism vs overhead. **Retention vs cost**: frozen/searchable snapshots let you keep more history cheaply — the threshold is how often old data is actually queried.

**Maps to Argus.** This is the logging/metrics/alerting fabric for the Argus backend and the exact pattern for rule-based clinical-safety alerting on device telemetry (e.g., firing on out-of-range or anomalous readings).

### (B) ASCII diagram
```
[trading data sources] ─► [Beats / Logstash] ─► [Elasticsearch]
                                                     │  ILM
        ┌────────────────────────────────────────────┼───────────────────────────────┐
        ▼                  ▼                          ▼                                ▼
   HOT (NVMe,         WARM (SSD, force-merged,   COLD (searchable             FROZEN / DELETE
   primaries+repl)    shrunk) after ~7d          snapshots) after ~30d        after ~90d
        │
        ▼
[Kibana dashboards + anomaly alerting rules]   ── cross-cluster replication ──► [DR cluster]
COST LEVER: hot-warm-cold tiering + searchable snapshots = 60–80% storage savings.
DR: replica shards + CCR + SLM snapshots to object storage.
```

---

<a name="esg"></a>
## §11 — MSCI GREEN CAPEX: ESG / financial data pipeline (ESG/CapEx metrics from 10k+ records → sustainability research / investor reporting)

### (A) Full walkthrough
**Problem & requirements.** Produce trustworthy, lineage-tracked ESG/CapEx metrics for investor reporting. Non-functional requirements: correctness and auditability over latency; reproducible batch runs; governed access; and data-quality SLAs.

**Architecture.** Batch ETL via **Dataflow** and/or **dbt** into **BigQuery**, organized as a **medallion (bronze/silver/gold)** architecture: **bronze** is raw external tables on GCS (immutable, for audit/lineage/reprocessing); **silver** is cleaned, conformed, deduplicated — the enterprise view; **gold** is governed, business-ready marts. **Data-quality gates** combine **Great Expectations** (rigorous declarative validation at ingestion and at the bronze→silver boundary) with **dbt tests** (structural/relational — unique, not_null, relationships, source freshness — at transform time). **Data lineage** runs through **Dataplex** (plus dbt docs), and governed marts surface in **Looker**.

**Data model.** dbt models follow naming conventions (`stg_`, `int_`, `fct_`/`dim_`); bronze is materialized as views (always fresh, no storage cost), silver is incremental, and gold is tables; significant gold tables are **versioned** (v1/v2) so you never silently break a downstream report.

**Scaling.** BigQuery is serverless and scales storage + compute across all layers; Dataflow autoscales heavy transforms; incremental models limit recompute; gold tables are partitioned/clustered for query performance.

**Failure/DR.** Bronze immutability enables full reprocessing; runs are idempotent keyed by source hash; BigQuery is multi-region; orchestration (Dagster/Cloud Composer with asset-based dependencies) retries; and quality gates **fail-fast** before bad data reaches gold. RPO≈0 (bronze retained), RTO = re-run time.

**Observability.** dbt test pass rates, Great Expectations results, source freshness, and row-count anomalies (Soda/Monte-Carlo-style), with lineage graphs in Dataplex.

**Security/compliance.** Column/row-level governance; IAM least-privilege per dataset; audit logs; SOC2-aligned controls; lineage for regulatory/investor traceability.

**Cost.** Views for bronze (no storage), incremental silver, partition/cluster gold, BigQuery slot management, and caching of deterministic steps.

**Tradeoffs.** **dbt-only vs Dataflow**: SQL-centric simplicity vs complex/streaming transforms. **Great Expectations vs dbt tests**: rigorous and heavier vs lightweight in-code — you combine them (GE at the bronze→silver checkpoint, dbt tests on silver/gold). **ELT-in-warehouse vs ETL-in-lake**: the threshold is transform complexity and whether you need warehouse compute.

**Maps to Argus.** This is the governed analytics/reporting layer for Argus — clinical-study metrics, population dashboards, and investor/regulatory reporting — with lineage and data-quality gates that a regulator or auditor can follow.

### (B) ASCII diagram
```
[10k+ financial records] ─► [GCS raw] ──► BRONZE (external tables / views, immutable)
                                              │  Great Expectations gate
                                              ▼
                                         SILVER (dbt: cleaned/conformed/deduped, incremental)
                                              │  dbt tests (unique/not_null/relationships/freshness)
                                              ▼
                                         GOLD (governed marts, versioned tables, partitioned)
                                              │
                              ┌───────────────┴───────────────┐
                              ▼                                ▼
                       [Looker reporting]              [Dataplex lineage]
ORCHESTRATION: Dagster / Cloud Composer (asset-based, retries, fail-fast quality gates).
DR: bronze immutability → full reprocessing; idempotent runs keyed by source hash.
```

---

<a name="three-tier"></a>
## §12 — EARLIER ROLES: classic 3-tier enterprise web (Angular SPA + Java/Spring REST + RDBMS, containerized, CI/CD)

### (A) Full walkthrough
**Problem & requirements.** A standard transactional enterprise web app. Non-functional requirements: API p95 < 200–300 ms; 99.9% availability; **strong consistency** for transactional writes.

**Architecture.** An **Angular SPA** (static assets served from a CDN) calls a **Spring Boot REST API** (stateless, containerized on Kubernetes) backed by an **RDBMS** (PostgreSQL/MySQL) with read replicas; a **Redis** cache fronts hot reads; an **API gateway + load balancer** sit in front. Scaling is the textbook story: the stateless API scales behind the HPA, the database scales reads via replicas and connection pooling, and the cache absorbs hot reads. Failure/DR: a multi-AZ database with a synchronous standby (RPO≈0) and automated failover (RTO minutes), retries plus circuit breakers (Resilience4j), and a DLQ for async jobs. Observability: Micrometer→Prometheus metrics, ELK logs, OpenTelemetry traces. Security: OAuth2/JWT, TLS, a secrets manager, OWASP controls. CI/CD: Git → build → test → containerize → scan → deploy via blue-green/canary. The main tradeoff is **monolith vs microservices** (simplicity vs independent scalability) and **SQL vs NoSQL** (ACID vs scale/flexibility) — the threshold is team size and the consistency requirement.

**Maps to Argus.** This is the baseline for the companion-app backend and internal tools — the stable, well-understood tier on top of which the ML/edge complexity is layered.

### (B) ASCII diagram
```
[Angular SPA] ─CDN─► [API gateway / LB] ─► [Spring Boot REST (stateless, K8s, HPA)]
                                                   │            │ cache
                                                   ▼            ▼
                                          [RDBMS primary]   [Redis]
                                                   │  sync standby (RPO≈0)
                                                   ▼
                                          [RDBMS standby + read replicas]
RESILIENCE: Resilience4j retries/circuit-breakers; DLQ for async jobs.
CI/CD: build → test → scan → blue-green/canary deploy.
```

---

<a name="appendix"></a>
## APPENDIX — numbers to memorize · resources · honest caveats

### Hard numbers to drop (3–4 per project signals mastery)
> *Plain-language breakdowns of any formula behind these scores (MARD, the rare-event alarm chance, the agreement plot, etc.) are in the Master Prep Guide, Appendix C.*
- **vLLM**: PagedAttention keeps KV-cache waste <4%; **up to 24× HuggingFace Transformers** throughput (PagedAttention paper), 2.2–3.5× over TGI.
- **S-LoRA**: "Unified Paging" serves up to **~2,000 adapters** on one GPU, **up to 4×** over naïve vLLM LoRA.
- **Cloud Run / Vertex**: scale-to-zero (`min_replica_count=0`) — pay only during bursts.
- **Elasticsearch ILM**: hot-warm-cold tiering = **60–80% storage savings** at sub-second recent-query latency.
- **LangGraph checkpointers**: Redis ~1–2 ms/checkpoint, Postgres ~20–50 ms/checkpoint; keep state <10 KB.
- **INT8 quantization**: ~75% smaller, 2–4× faster, <1% accuracy loss (calibrated).
- **Dexcom G7** (minimally-invasive CGM): ~**8.2% MARD** (Garg et al., J Diabetes Sci Technol 2022, 316 participants / 77,774 matched pairs vs YSI) — the bar to frame Argus against.
- **PH-LLM**: 79% sleep / 88% fitness on expert exams, beating human experts (76% / 71%).
- **FedHealth** (federated transfer learning, wearables): +5.3% accuracy vs non-federated baseline.
- Your own: **−99.98% cost** ($10→$0.002/1k), **2h→15m** turnaround, **150→90 ms** (−40%) ONNX, **84%** attribute accuracy, **126k** posts, **10M+** records, **1,500+ users / 52+ countries**, **−40%** incident resolution, **85%** MRI accuracy.

### Learning resources (URLs)
- *Designing Machine Learning Systems*, Chip Huyen — https://huyenchip.com/mlops/ · Made With ML — https://madewithml.com
- Google Cloud Architecture Center — https://cloud.google.com/architecture · MLOps-with-Vertex reference — https://cloud.google.com/architecture/architecture-for-mlops-using-tfx-kubeflow-pipelines-and-cloud-build · Healthcare API — https://cloud.google.com/healthcare-api
- FDA AI/ML SaMD hub — https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-software-medical-device · PCCP final guidance (Dec 2024, FDA-2024-D-2338)
- vLLM docs (LoRA, structured outputs) — https://docs.vllm.ai · LoRAX — https://github.com/predibase/lorax · S-LoRA — https://arxiv.org/abs/2311.03285
- Kappa/streaming — https://www.kai-waehner.de · Apache Flink docs — https://flink.apache.org · Confluent/Kafka docs
- Elasticsearch ILM / data tiers — https://www.elastic.co/docs/manage-data/lifecycle
- LangGraph persistence — https://docs.langchain.com · Redis+LangGraph — https://redis.io/blog
- ONNX Runtime mobile — https://onnxruntime.ai/docs/tutorials/mobile · LiteRT — https://ai.google.dev/edge/litert
- DICOMweb standard — https://www.dicomstandard.org/using/dicomweb · OHIF — https://ohif.org
- PH-LLM — https://research.google/blog/advancing-personal-health-and-wellness-insights-with-ai · ByteByteGo ML System Design — https://www.youtube.com/@ByteByteGo

### Honest caveats (carry these into the room)
- **Your project metrics** (84% accuracy, −99.98% cost, 150→90 ms, 90%+ recall, −40% incident resolution, 85% MRI, 1,500+ users, 126k posts) are measured outcomes of *your* projects — present them as such, not as industry benchmarks. If pushed on scale, say: *"at internship scale we ran X; to productionize to N users I'd evolve it to Y."*
- **Vendor/blog figures** (Punica "12×," XGrammar "5× TPOT") are vendor claims — quote them as claims. The vLLM "up to 24×" and S-LoRA "up to 4× / ~2,000 adapters" come from the PagedAttention paper and arXiv:2311.03285 respectively.
- **Commercial CGM accuracy** (Dexcom G7 ~8.2% MARD) is from *minimally-invasive* devices; **non-invasive PPG glucose is an unsolved research problem**, and accuracy is worst in the hypoglycemic range — exactly where Zone D risk lives. Don't present Argus as matching commercial CGM accuracy.
- **Regulatory specifics** (PCCP Dec 4 2024 / FDA-2024-D-2338, GMLP 10 principles, 510(k)/De Novo/PMA, 21 CFR Part 11) are accurate as of mid-2026 but evolve — verify before any submission claim.
- **Don't assert KOS uses Blackwell/RTX 6000** — that's unverified. Say: *"GPU training on whatever cloud you've standardized on; quantized models pushed to the edge for cost and latency,"* and adapt if they confirm hardware.
- **Version-dependent details** (vLLM guided-decoding backend defaults, LangGraph checkpoint latencies, Vertex/Cloud Run scale-to-zero params) shift across releases — verify against current docs.

---

<a name="aws"></a>
## §13 — ⭐ AWS RE-DERIVATION (KOS runs on AWS — read this before the trial)

> **Why this section exists.** A current KOS AI/ML engineer's profile (Wendon Song) confirms KOS runs on **AWS**, specifically **RDS PostgreSQL** (clinical data), **DynamoDB** (high-throughput telemetry/events), **EKS** (Kubernetes), and **containerized CI/CD** (Docker + AWS), at ~99.99% uptime. My project docs above were written in GCP terms. This section **re-derives** the key designs in *correct* AWS — not a name-swap. Each service has a one-line "**why this, not the alternative**" so I can defend every box.
>
> **Honesty rule — confirmed vs. recommended.** I only *know* RDS PostgreSQL + DynamoDB + EKS + containerized CI/CD (marked ✅ **CONFIRMED**). Everything else is my **◆ best-practice recommendation** for how a shop like KOS would build it — correct and defensible AWS, but I will say *"I'd design it on SageMaker/Kinesis/etc."*, never *"KOS uses…"*, so I never overclaim their stack (same discipline as not repeating their marketing).

### (A) GCP → AWS mapping table (what's confirmed, what's best-practice, and why)

| Job in the pipeline | GCP (old docs) | Correct AWS | Why this AWS service, **not** the alternative | KOS? |
|---|---|---|---|---|
| Object/file storage | Cloud Storage (GCS) | **S3** | Durability standard + native event source for pipelines | ◆ rec |
| Object-event trigger | object-finalize → Pub/Sub | **S3 Event Notification → EventBridge / SNS / SQS** | S3 emits events natively; EventBridge routes/filters, SQS gives a durable work queue | ◆ rec |
| Streaming ingest (ordered) | Pub/Sub | **Kinesis Data Streams** | Ordered + replayable + sharded with a retention window — needed for PPG ordering & reprocessing. **SNS/SQS have no ordering/replay** → use them for fan-out, not the stream | ◆ rec |
| Stream processing | Dataflow / Flink | **Managed Service for Apache Flink (KDA)** or **Flink on EKS** | Keeps exactly-once-via-checkpoints. Managed = less ops; Flink-on-EKS = control (KOS has EKS) | ◆ rec |
| Simple fan-out / decoupling | Pub/Sub (as queue) | **SNS (fan-out) + SQS (work queue, has DLQ)** | SNS pushes to many subscribers; SQS holds work durably with a built-in dead-letter queue | ◆ rec |
| Clinical record store | BigQuery / Postgres | **RDS PostgreSQL (Multi-AZ)** | Relational integrity, joins, ACID transactions for clinical data; Multi-AZ failover. **Not DynamoDB** — clinical data needs joins/consistency | ✅ **CONFIRMED** |
| High-throughput telemetry | (Bigtable-like) | **DynamoDB** | Single-digit-ms writes at massive scale, serverless. **Not RDS** — telemetry is key-value, high-write, no joins | ✅ **CONFIRMED** |
| Time-series (PPG/glucose) | Timeseries in BQ | **Amazon Timestream** | Purpose-built: auto hot→cold tiering, cheap time-window queries. **Not DynamoDB** — time-range scans on Dynamo need careful keys & get costly | ◆ rec |
| Analytics warehouse | BigQuery | **Athena-on-S3** (serverless) or **Redshift** (heavy) | Athena = no cluster, pay-per-query, data already in S3; Redshift = repeated heavy analytics | ◆ rec |
| Container orchestration | GKE | **EKS** | Managed Kubernetes — matches KOS | ✅ **CONFIRMED** |
| Serverless containers | Cloud Run | **ECS Fargate** (services) / **Lambda** (event glue) | **Fargate vs Lambda:** Fargate for long-lived/large/ML containers; Lambda for short (<15 min) event glue. **Cloud Run ≈ Fargate, NOT Lambda** | ◆ (CI/CD ✅) |
| ML training | Vertex Training | **SageMaker Training Jobs** | Managed distributed training + spot + ties to Registry/Monitor | ◆ rec |
| Feature store | Vertex FS / Feast | **SageMaker Feature Store** | Online (serving) + offline (training) → train/serve parity | ◆ rec |
| Model registry | Vertex Model Registry | **SageMaker Model Registry** | Versioning + approval gates → FDA change-control story | ◆ rec |
| Online inference | Vertex endpoint | **SageMaker real-time endpoint**; **Serverless Inference** for spiky | **Real-time vs Serverless:** real-time = always-warm low p99 (clinical); Serverless = scale-to-zero, cold starts (bursty/batch) | ◆ rec |
| Edge model compile | (none) | **SageMaker Neo + IoT Greengrass** | Neo compiles/quantizes for the target MCU; Greengrass manages edge deploy/OTA | ◆ rec |
| Wearable connectivity | IoT Core | **AWS IoT Core** (+ **Greengrass** at edge) | MQTT device gateway, device shadows, fleet mgmt for millions of devices | ◆ rec |
| Model monitoring | Vertex Monitoring | **SageMaker Model Monitor** | Scheduled data/prediction drift → triggers retrain | ◆ rec |
| Hot cache / WS backplane | Redis (Memorystore) | **ElastiCache (Redis)** | Sub-ms cache + Socket.IO pub/sub backplane | ◆ rec |
| Clinical FHIR store | Cloud Healthcare API | **AWS HealthLake** | Managed FHIR datastore, HIPAA-eligible, built-in analytics | ◆ rec |
| Medical imaging store | Healthcare API (DICOM) | **AWS HealthImaging** | Managed DICOMweb (STOW/QIDO/WADO-RS), HIPAA-eligible | ◆ rec |
| Secrets / keys | CMEK | **KMS** (+ Secrets Manager) | Customer-managed keys + secret rotation — mandatory under HIPAA | ◆ rec |
| Network isolation | VPC Service Controls | **VPC + PrivateLink + Security Groups** | PrivateLink keeps service traffic off the public internet | ◆ rec |
| Audit trail | Cloud Audit Logs | **CloudTrail** (+ S3 Object Lock / WORM) | Immutable API audit → **21 CFR Part 11** compliance | ◆ rec |
| Observability | Cloud Monitoring/Logging | **CloudWatch + X-Ray** | Metrics/logs/alarms + distributed tracing | ◆ rec |
| CI identity (keyless) | Workload Identity Fed | **IAM Roles + OIDC for GitHub Actions** | Short-lived creds, no long-lived keys | ◆ rec |
| Push notifications | FCM/APNs (direct) | **SNS Mobile Push** (→ FCM/APNs) or direct | SNS Mobile Push unifies FCM+APNs fan-out | ◆ rec |
| CDN | Cloud CDN | **CloudFront** | Edge cache for tiles/static assets | ◆ rec |
| Orchestration (pipelines) | Vertex Pipelines (KFP) | **SageMaker Pipelines** or **Step Functions + MWAA (Airflow)** | SageMaker Pipelines for ML DAGs; Step Functions for general workflow | ◆ rec |
| IaC | Terraform | **Terraform** (keep) | Cloud-agnostic — no reason to switch to CDK/CloudFormation | ◆ rec |
| Doc OCR/layout | Document AI | **Amazon Textract** (+ **Comprehend** for NLP) | Managed OCR/forms/tables; Comprehend for entity extraction | ◆ rec |
| Graph DB (ARIA) | Neo4j | **Neptune** or self-managed Neo4j on EKS | Neptune = managed graph; Neo4j-on-EKS = Cypher familiarity | ◆ rec |

---

### (B) ARGUS, re-derived in correct AWS ⭐

**Edge (device) — two ways to defend, pick by lock-in tolerance & fleet size:**

The on-device pipeline itself is unchanged (it's hardware/firmware, not cloud): multi-wavelength PPG → on-MCU DSP (bandpass 0.5–8 Hz → accel-referenced motion removal → SQI gate → windowing) → **quantized INT8 TinyML** → on-device glucose estimate + **offline hypo alert** (safety-critical, recall-favored, must NOT depend on a cloud round-trip) → dual-MCU (nRF52/nRF53 or STM32 + BLE SoC) → dual-bank signed OTA with auto-rollback → BLE store-and-forward.

- **Option 1 — Cloud-agnostic firmware (current):** ONNX Runtime Mobile / LiteRT INT8, dual-bank signed OTA, your own update server. **Defend with:** portable, no vendor lock-in, and *honest* — KOS hasn't confirmed an edge stack. **Pick when:** small/early fleet, want portability, or unsure of cloud commitment.
- **Option 2 — AWS-committed edge:** **SageMaker Neo** compiles + quantizes the model for the specific MCU/target; **IoT Greengrass** runs/【manages the model at the edge and does fleet OTA; **IoT Core** is the MQTT device gateway with **device shadows** (last-known state per device) and fleet management. **Defend with:** concrete managed fleet at **millions of devices**, OTA cohorts, device shadows. **Pick when:** large fleet + already all-in on AWS (KOS is).
- **The flip:** portability/lock-in tolerance × fleet size. Small/uncertain → firmware; millions-of-devices on AWS → Greengrass + Neo + IoT Core.

**Cloud path (re-derived AWS):**

```
ARGUS DEVICE (edge above) ──BLE store-&-forward──► COMPANION APP (RN / Swift / Kotlin)
        │ MQTT over TLS
        ▼
[AWS IoT Core] ── device gateway · shadows · fleet mgmt (millions of devices)   ◆rec
        │ IoT Rule →
        ▼
[Kinesis Data Streams] ── ordered, replayable PPG/glucose telemetry, sharded by deviceId   ◆rec
        │  (exactly-once downstream via Flink checkpoints + idempotent writes)
        ▼
[Managed Flink (KDA)] ── validate · window · feature-ize (exactly-once)   ◆rec
        │           ├──► [DynamoDB]   raw high-throughput telemetry/events        ✅CONFIRMED
        │           ├──► [Timestream] time-series PPG/glucose for range queries    ◆rec
        │           └──► [SageMaker Feature Store] online+offline (train/serve parity) ◆rec
        ▼
[RDS PostgreSQL Multi-AZ] ── clinical records · per-user calibration · profile   ✅CONFIRMED
[AWS HealthLake (FHIR)]   ── clinical interoperability store                       ◆rec
        ▼
TRAINING (build-from-scratch — KOS does NOT fine-tune):
   [SageMaker Training] global model + per-user calibration / LoRA-style adapter   ◆rec
   (multi-model RL workflows per Wendon's profile)
        ▼
[SageMaker Model Registry] ── version + approval gate (FDA change-control)         ◆rec
        ▼
SERVING — FOOD-PHOTO VLM + LLM-INSIGHTS — two ways, AWS-only (see (D) below):
   [SageMaker real-time endpoint]  managed, autoscaling  ── OR ──
   [vLLM / TGI container on EKS]   self-hosted, custom batching (KOS has EKS)       ◆rec
   [SageMaker Serverless Inference] for bursty/rare insight calls
        ▼
EDGE DEPLOY: [SageMaker Neo → IoT Greengrass] compiled model → OTA (canary/staged) under PCCP+GMLP  ◆rec
        ▼
MONITORING: [SageMaker Model Monitor] drift + [CloudWatch] Clarke-grid zones / MARD / KS-drift → retrain  ◆rec
PRIVACY/COMPLIANCE: federated learning (updates only) · KMS · VPC+PrivateLink · CloudTrail (21 CFR Part 11) · BAA  ◆rec
   THRESHOLDS: hypo alert stays ON-DEVICE (offline, recall-favored) — never a cloud round-trip.
   PHI in cloud → BAA + KMS + PrivateLink mandatory.
   Clarke Zone C/D/E rising → HALT OTA rollout, trigger retrain.
```

**Per-box "why this, not the alternative" (Argus):**
- **IoT Core (not raw API Gateway):** device gateway gives MQTT, device shadows (last-known state when offline), and fleet management built for millions of devices; API Gateway is for request/response apps, not device fleets.
- **Kinesis (not SNS/SQS) for the PPG stream:** you need **ordering + replay** to reconstruct a glucose trace and to reprocess with a new model; SNS/SQS don't preserve order or let you replay.
- **DynamoDB for telemetry, RDS for clinical (the headline split):** telemetry is high-write key-value with no joins → DynamoDB's single-digit-ms writes; clinical records need joins, transactions, and consistency → RDS PostgreSQL. *This is the exact split Wendon confirmed — lead with it.*
- **Timestream (not DynamoDB) for the time-series:** "give me this device's last 24 h" is a time-range query; Timestream tiers hot→cold automatically and answers windows cheaply, whereas the same on DynamoDB needs careful composite keys and gets expensive.
- **SageMaker real-time (not Serverless) for clinical inference:** always-warm = predictable low p99; Serverless has cold starts. Use Serverless only for bursty/rare insight calls.
- **Multi-AZ RDS:** synchronous standby → RPO≈0, automatic failover → RTO minutes for clinical data.
- **On-device hypo alert (not cloud):** a low-glucose alarm cannot depend on connectivity; safety-critical inference lives on the MCU and favors recall (a missed severe hypo ≫ a false alarm).

**Honest caveat (unchanged, say it):** non-invasive PPG glucose is an **unsolved research problem**, worst in the **hypoglycemic range** (exactly where Clarke Zone D risk lives); minimally-invasive CGMs are now single-digit MARD (**Dexcom G7 ~8.2%**). Use **MARD + Clarke/Parkes grid**, not plain accuracy; train/test with a **subject-wise split** (never the same person in both) and say so unprompted; lead with the **published ASONAM 2023 (2nd Best Paper)** as the strongest verified credential.

---

### (C) MSCI GenAI document pipeline, re-derived in correct AWS

```
[financial PDFs] ──► [S3 landing] ──S3 Event→ [EventBridge] ──► [SQS work queue]
                                                                      │
                                                                      ▼
                                          [ECS Fargate workers: parse/normalize, autoscale on queue depth]
                                                                      │
                                                                      ▼
                                              [Amazon Textract: OCR/layout]  (+ Comprehend for NLP)
                                                                      │
                                                                      ▼
                          [ECS Fargate / Lambda: ONNX-quantized extractor  <100 ms]
                          (Lambda if per-doc <15 min & spiky; Fargate if long/large)
                                                                      │
                          ┌───────────────────────────────────────────┴───────────────┐
                          ▼                                                            ▼
              [Athena-on-S3  bronze→silver→gold]                    [low-confidence → SQS review queue]
                          │  (keyed by doc hash, idempotent)                    │ human-in-the-loop UI
                          ▼                                                     ▼
              [QuickSight dashboards]                              [verified labels → S3 → retrain]
ORCHESTRATION: Step Functions (or SageMaker Pipelines). IaC: Terraform.
FAILURE: SQS DLQ + retry-with-backoff; idempotent writes (doc hash); poison-pill → DLQ.
DR: S3 cross-region replication (RPO≈0 on object durability, RTO minutes).
COST: the −99.98% ($10→$0.002/1k) still comes from (1) prompt-engineering instead of per-doc training, and (2) quantized ONNX on scale-to-zero compute (Fargate scale-in / Lambda / SageMaker Serverless) so you pay only during bursts.
```

**Per-box "why this, not the alternative" (MSCI):**
- **SQS work queue (not just EventBridge):** EventBridge routes events but isn't a durable backlog; SQS holds 100k docs as a buffered, retryable work queue with a built-in DLQ for poison-pill docs.
- **Fargate workers (not Lambda) for parsing:** parsing large PDFs can exceed Lambda's 15-min / memory limits; Fargate handles long/large jobs and scales in to ~zero on queue depth. Use **Lambda** only for short, spiky event glue.
- **Textract (not custom OCR):** managed OCR/forms/tables — accuracy without standing up an OCR stack; the tradeoff is cost/control vs. a custom model.
- **Athena-on-S3 (not Redshift) for the medallion:** the data already lives in S3 and queries are intermittent (per-run analytics), so pay-per-query Athena beats a standing Redshift cluster. Flip to **Redshift** if analytics become heavy and repeated.
- **SageMaker Serverless / Fargate scale-to-zero (the cost lever):** you pay only during the burst — this is the AWS expression of the same scale-to-zero economics that produced the −99.98% number.

---

### (D) Food-photo VLM + LLM-insights serving — BOTH AWS options + the flip

This sits inside Argus (and File 1 §4). Spec **both**, AWS-only:

| | **SageMaker real-time endpoint** | **vLLM / TGI container on EKS** |
|---|---|---|
| What it is | Managed model server; you deploy a model, AWS runs + autoscales the GPU fleet | You run vLLM (PagedAttention) or TGI yourself in a container on KOS's confirmed Kubernetes |
| Defend with | Fastest to ship, least ops, good when traffic is steady-ish; integrates with Registry/Monitor | Cheaper at high steady QPS; full control of **continuous batching + multi-LoRA** (per-user adapters via S-LoRA/LoRAX); no per-endpoint markup |
| Weakness | Per-endpoint cost; less control of batching | You operate it (scaling, upgrades, GPU bin-packing) |
| **Bursty/rare** | **SageMaker Serverless Inference** (scale-to-zero, cold-start OK) | — |

**The flip (say this):** below ~steady high QPS, or when ops is thin → **managed SageMaker**; above it, or when you need custom batching + many per-user LoRA adapters + cost control at scale → **vLLM-on-EKS**. Rare/bursty insight calls → **SageMaker Serverless**. (This reuses your ChartDesign multi-LoRA serving muscle — §7 — now on EKS.)

---

### (E) The KOS system-design answer, in AWS

Prompt you'll likely get: *"Design the system that collects data from four clinical studies, retrains the model from scratch every night, safety-checks it, and ships it to the watch + phone."*

```
4 STUDY SITES ──(SFTP/HTTPS, signed)──► [S3 raw study landing]  (per-site prefix, KMS-encrypted)
        │ S3 Event → EventBridge → SQS
        ▼
[ECS Fargate ingest/validate] ── schema + range checks, de-identify, align meals↔sensor by timestamp
        ├──► [RDS PostgreSQL] clinical records (joins, consistency)        ✅CONFIRMED
        ├──► [DynamoDB] device telemetry/events                            ✅CONFIRMED
        ├──► [Timestream] PPG/glucose time-series                          ◆rec
        └──► [SageMaker Feature Store] train/serve parity                  ◆rec
        ▼
NIGHTLY (Step Functions / EventBridge Scheduler):
   [SageMaker Training] retrain FROM SCRATCH on all studies (build-from-scratch — no fine-tune)  ◆rec
        ▼
   [SAFETY GATE] hold-out eval, SUBJECT-WISE split → MARD + Clarke/Parkes zones must pass bar
        │  fail → STOP (no ship)   pass → register
        ▼
   [SageMaker Model Registry] version + approval                          ◆rec
        ▼
SHIP: [SageMaker Neo → IoT Greengrass] OTA to watches (canary cohort → staged), PCCP+GMLP   ◆rec
      [SageMaker endpoint / vLLM-on-EKS] cloud serving for phone insights                    ◆rec
        ▼
MONITOR: [Model Monitor + CloudWatch] Clarke zones, MARD, KS-drift → auto-trigger retrain
COMPLIANCE: BAA · KMS · VPC+PrivateLink · CloudTrail/21 CFR Part 11 · least-privilege IAM
   RULE: hypo alert runs ON-DEVICE offline. Zone C/D/E rising → HALT OTA + retrain.
   THRESHOLD: ship only if subject-wise hold-out passes the safety bar — never on plain accuracy.
```

The two boxes that signal you understand KOS specifically: the **RDS-clinical / DynamoDB-telemetry split** and the **subject-wise safety gate before any OTA**. Most candidates ship on aggregate accuracy; you gate on the Clarke grid with a person-out split, and you halt the rollout when Zone D rises.

---

### (F) AWS equivalents for your other projects (one-liners, so any prompt is covered)

- **Sourceable (real-time maps):** WebSocket gateway (Node) on **EKS**; **ElastiCache Redis** pub/sub backplane (Socket.IO adapter); **RDS PostgreSQL + PostGIS** (GiST/`ST_DWithin`); **CloudFront** for tiles; push via **SNS Mobile Push → FCM/APNs**; **Amazon Lex** in place of Dialogflow; **MSK (Kafka)** or Kinesis for the push queue; geo-DNS via **Route 53 latency routing**. *Why:* managed Kubernetes + managed Redis keep the sticky-handshake-only + backplane design intact.
- **MRI / Mayo (medical imaging):** **AWS HealthImaging** (managed DICOMweb STOW/QIDO/WADO-RS) instead of Cloud Healthcare API; ONNX CNN on a **SageMaker real-time endpoint** (or **ECS Fargate GPU**); shadow-mode; **CloudTrail** 21 CFR Part 11; **BAA + KMS**. *Why:* HealthImaging is the AWS-native HIPAA DICOM store; fail-open so the radiologist is never gated on the model.
- **UNet/DDPM on-device:** unchanged at the edge (ONNX Runtime Mobile / LiteRT, INT8/FP16); on AWS, compile with **SageMaker Neo** and roll out via **IoT Greengrass**; cloud fallback on a **SageMaker endpoint**. *Why:* same quantization/EP-selection discipline; AWS only manages compile + OTA.
- **ChartDesign (multi-LoRA serving):** **vLLM/TGI on EKS** with `--enable-lora` (S-LoRA/LoRAX for thousands of adapters), guided JSON (xgrammar); adapters cached in **S3**; **SageMaker endpoint** as the managed alternative. *Why:* EKS gives the batching control multi-LoRA needs; S3 is the adapter registry store. **This is the direct template for Argus per-user calibration adapters + the PH-LLM insights model.**
- **ARIA (multi-agent):** LangGraph; checkpointer in **RDS PostgreSQL** (durable/audit) or **ElastiCache Redis** (fast); **Neptune** (or Neo4j-on-EKS) for the blast-radius graph; **FastAPI on EKS**; **SQS** fan-out; secrets in **Secrets Manager**. *Why:* regulated audit trail → Postgres checkpointer; Neptune is the managed graph DB.
- **CSSI (streaming anomaly):** **MSK (Kafka)** or **Kinesis** as the append-only log; **Managed Flink** for exactly-once windowed features; results to **Timestream**; **OpenSearch Service** (managed ELK) with ILM hot-warm-cold + snapshots to **S3**; **SageMaker Feature Store** for train/serve parity. *Why:* Kappa architecture maps cleanly; OpenSearch is AWS-managed Elasticsearch.
- **Nomura (observability/ELK):** **OpenSearch Service** (Beats/Logstash → OpenSearch → Dashboards), ILM tiering, **cross-cluster replication** + **SLM snapshots to S3**. *Why:* AWS-managed Elastic stack with the same 60–80% storage-saving tiering lever.
- **MSCI Green Capex (ESG pipeline):** **Glue / dbt** ETL into **Redshift** (or **Athena-on-S3**) in a medallion bronze/silver/gold; **Great Expectations** + dbt tests; lineage via **Glue Data Catalog / DataZone**; dashboards in **QuickSight**; orchestration **MWAA (Airflow)**. *Why:* Glue is serverless Spark ETL; Redshift/Athena replace BigQuery; DataZone replaces Dataplex for governance.
- **3-tier enterprise web:** SPA on **S3 + CloudFront**; **Spring Boot on EKS** (HPA); **RDS Multi-AZ** + read replicas; **ElastiCache Redis**; **ALB + API Gateway**; secrets in **Secrets Manager**; CI/CD build→test→scan→blue-green. *Why:* textbook AWS 3-tier; the stable base the ML/edge complexity layers onto.
