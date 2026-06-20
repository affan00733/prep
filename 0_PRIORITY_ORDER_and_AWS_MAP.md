# 🎯 KOS AI TRIAL — MASTER PRIORITY ORDER (study start→end) + AWS MAP

> **How to use this:** study top-to-bottom. **🔴 CRITICAL** = master fully (where you get hired) · **🟡 DO** = know it, don't over-invest · **⚪ SKIP/LIGHT** = skim, lean on AI tools on the day, or skip.
> **Goal:** be visibly the best multimodal-health-AI designer they test, with the medical discipline + honesty to ship it. **KOS runs on AWS** — say every "for real" design in AWS (see the mapping table at the bottom + System Design doc §13 + Master §5.5).
> **Honesty guardrails (carry into every answer):** non-invasive PPG glucose is unsolved (worst in the low/hypo range; **Dexcom G7 ~8.2% MARD** is the bar); KOS's public accuracy/funding/FDA/Stanford claims are **unverified marketing**; lead with your **ASONAM 2023 (2nd Best Paper)**; use **MARD + Clarke/Parkes grid**, not plain accuracy; state the **subject-wise split** unprompted.

---

## PART 0 — ⭐ SECTION 1 REPLACEMENT (skip all of Master §1 — these 5 lines ARE §1 for you)

> Master §1 deep math (FFT internals, filtfilt, Welch, windowing, spectrogram, wavelets) and Appendix C2/C5–C9 are **skipped**. Everything §1 gives you for this role is the five sentences below. Plus §2.7 (ECG, one line). Say these in words; skip the math behind them.

- **Filter (bandpass):** Keep the heartbeat band (~0.5–8 Hz) and drop slow drift + high-frequency noise, so the PPG signal is clean before the model sees it.
- **FFT / frequencies:** Any signal is a mix of fast and slow rhythms; the FFT lists how much of each is present — useful for spotting heart rate or noise.
- **Sampling / Nyquist:** Sample at least 2× as fast as the quickest thing you care about, or it aliases (shows up as a fake slow wave).
- **Convolution:** A sliding filter that scans the signal for a local shape — the exact same operation a Conv1D in a CNN uses. (Already yours from §3.1.)
- **ECG (§2.7, one line):** The heartbeat's electrical trace — the P, QRS, and T spikes mark the phases of each beat.

**That's the whole of §1 + §2.7. Learn these from here; do NOT open Master §1.**

---

## PART 1 — SECTION-BY-SECTION STUDY ORDER (every section, all 5 files)

| # | File | Section | Verdict | Why / what to do |
|---|------|---------|---------|------------------|
| 1 | Playbook | §0 One most important thing | 🔴 | The "be excellent at ONE thing" anchor |
| 2 | Playbook | §6 Six ways the day could go | 🔴 | Know your move for each lane |
| 3 | Playbook | §7 Top 1% / get hired | 🔴 | The behaviors that win the room |
| 4 | Master | §0 Strategy & the day | 🔴 | Sets where your hours go |
| 5 | Playbook | §1 Confirmed about the day | 🟡 | Read once |
| 6 | Both | Glossaries | 🟡 | Read once — makes the rest easy |
| 7 | Playbook | §3A AI/ML model design | 🔴 | Your main area — fill completely |
| 8 | Master | §4.2 Food-photo→sugar | 🔴 | The flagship |
| 9 | Master | §4.1 Signals→advice (PH-LLM) | 🔴 | Their NLP product |
| 10 | Master | §4.5 Likely questions | 🔴 | Rehearse these |
| 11 | Master | §3.1 Building blocks (CNN→transformer) | 🔴 | Core to your model |
| 12 | Master | §3.2 Simple baseline first | 🔴 | Signals maturity |
| 13 | Master | §3.3 ⭐ Cheating-data trap (person-split) | 🔴 | The #1 impressor — say unprompted |
| 14 | Master | §3.4 Number vs. category | 🔴 | Why their accuracy claim misleads |
| 15 | Master | §3.5 Uncertainty / abstention | 🔴 | Medical must-have |
| 16 | Master | §4.3 Practical AI techniques (RAG/LoRA) | 🟡 | The 3 tools + when to use each |
| 17 | Master | §4.4 Serving personalized add-ons cheaply | 🟡 | Your ChartDesign edge |
| 18 | Master | §3.6 Pre-built signal models | 🟡 | Test-2 name-drops (PaPaGei) |
| 19 | Master | §4.6 Refreshers | ⚪ | Only if rusty |
| 20 | File 4 | §0 How to run a system-design answer | 🔴 | The "rhythm" — say it aloud |
| 21 | File 4 | §1 ⭐ ARGUS | 🔴 | Lead with this; redraw in 3 min |
| 22 | File 4 | **§13 ⭐ AWS RE-DERIVATION** | 🔴 | **The AWS version of Argus + MSCI + KOS answer — THE trial version** |
| 23 | Master | §5.5 ⭐ AWS crash-course | 🔴 | Plain-words AWS + the depth quiz |
| 24 | Master | §5.2 Argus explained simply | 🔴 | Pairs with #21–22 |
| 25 | Master | §5.1 System-design recipe | 🔴 | Use for any prompt |
| 26 | File 4 | §4 CLIP Lab (multimodal RAG) | 🔴 | Strongest analog to the flagship |
| 27 | File 4 | §3 MSCI (99.98% cost cut) | 🔴 | Cheap serving — see §13(C) for AWS |
| 28 | File 4 | §2 Sourceable (real-time) | 🔴 | Maps to KOS live device data |
| 29 | Master | §5.3 Your projects "for real" | 🔴 | The 3 core builds |
| 30 | Master | §5.4 Likely prompts→which project | 🔴 | Know the mapping |
| 31 | File 4 | §5 Georgia Tech/Mayo MRI | 🟡 | Medical-AI cred; 150→90 ms |
| 32 | File 4 | §7 ChartDesign (LoRA, COLM 2026) | 🟡 | The LoRA *contrast* + credential |
| 33 | File 4 | §6 UNet/DDPM on-device | 🟡 | Edge proof (<150 ms) |
| 34 | File 4 | §9 CSSI streaming anomaly | 🟡 | → drift monitoring; 10M records |
| 35 | File 4 | §8 ARIA multi-agent | 🟡 | 1–2 lines if they probe agents |
| 36 | File 4 | §10 Nomura observability | ⚪ | 1-liner only |
| 37 | File 4 | §11 MSCI Green Capex | ⚪ | Skip — redundant with §3 |
| 38 | File 4 | §12 Earlier 3-tier web | ⚪ | Skip unless asked |
| 39 | File 4 | §13(F) AWS per-project one-liners | 🟡 | One AWS line per project — covers any prompt |
| 40 | File 4 | Appendix — numbers + caveats | 🔴 | Memorize numbers; carry caveats in |
| 41 | Playbook | §4 ⭐ TEST 2 (Q1–Q5) | 🔴 | Guaranteed scored hour — now AWS-flavored |
| 42 | Master | §6 Shrinking models | 🟡 | Concept + 150→90 ms; answers Test-2 Q2 |
| 43 | Master | §7.2 ⭐ Medical scores | 🔴 | Memorize |
| 44 | Master | Appendix C10 MARD | 🔴 | By hand |
| 45 | Master | Appendix C12 Bland-Altman | 🔴 | By hand |
| 46 | Master | Appendix C13 Rare-event / Bayes-PPV | 🔴 | By hand |
| 47 | Master | Appendix C11 MAE/RMSE · C14 sens/spec · C16 loss | 🔴 | Must-know basics |
| 48 | Playbook | §3F Conceptual ML | 🔴 | Overfitting, loss, fairness, person-split |
| 49 | Master | §7.1 General stats | 🟡 | Light review |
| 50 | Master | Appendix C1/C3/C4/C15/C17/C18 | 🟡 | Know the idea only |
| 51 | Master | §8 DSA practice (Groups 1→4) | 🔴 | Moving-window/signal-flavored first |
| 52 | Playbook | §3C Coding tasks (PyTorch) | 🔴 | Have ready |
| 53 | Playbook | §3D Code review | 🔴 | Spot data-leak bugs fast |
| 54 | Playbook | §3E Brainteasers | ⚪ | Don't grind (rare-event already in C13) |
| 55 | File 2 | §0 Confirmed by recruiter | 🔴 | Authoritative facts |
| 56 | File 2 | §2 What's the product | 🔴 | Know Argus + flagship cold |
| 57 | File 2 | §3 Unverified / misleading | 🔴 | The honesty layer |
| 58 | File 2 | §6 Smart verification questions | 🔴 | = your questions to ask them |
| 59 | File 2 | §1 reassuring · §4 people · §5 risk · §7 thresholds | 🟡 | Read once |
| 60 | Playbook | §8 Presentation + questions | 🔴 | Build the deck |
| 61 | Master | Appendix B Your work→KOS map | 🔴 | Say aloud; feeds the deck |
| 62 | Master | §2.6 ⭐ Why glucose-from-light is HARD | 🔴 | Most-likely deep signal question |
| 63 | Master | §2.1–2.4 PPG/SpO2/clean-up/motion | 🟡 | Concept level |
| 64 | Master | §2.8 Toolkits & datasets | 🟡 | Name-drop PPG-BP, PhysioCGM, NeuroKit2 |
| 65 | Master | §1 (all) | ⚪→📄 | **SKIP — replaced by PART 0 above (5 one-liners). Do not open §1.** |
| 66 | Master | Appendix C2/C5/C6/C7/C8/C9 | ⚪ | Skip the signal math (matches §1 skip) |
| 67 | Master | §2.5 HRV · §2.7 ECG | ⚪ | Light (basics only) |
| 68 | Master | Appendix C2/C5/C6/C7/C8/C9 | ⚪ | Skip the signal math |
| 69 | Playbook | §3B Signal processing | 🟡 | Concept overview |
| 70 | — | Full timed mock | 🔴 | Coding + signal + system + model + stats; rehearse aloud |
| 71 | Playbook | §5 Hour-by-hour plan | 🟡 | Read once before the day |
| 72 | Master | §10 On the day | 🟡 | Read the night before |
| 73 | Playbook | One-line reminder | 🔴 | Your "mind goes blank" lifeline |
| — | File 3 | Entire file (Logistics & Outreach) | ⚪ | Done — skip (Part 2 outreach optional) |
| — | Master | §9 Day-by-day (as written) | ⚪ | Replaced by this order |
| — | Master/File 4 | Appendix A / resources lists | ⚪ | Reference only, not study |

**Spine:** Blocks #7–41 are where you get hired (model design → AWS system design → Test 2); #43–48 is the credibility that makes them trust you; #51–69 keep you from getting tripped up.

---

## PART 2 — GCP → AWS MAPPING (what's confirmed, what's best-practice, why)

> **✅ CONFIRMED (from KOS engineer's profile):** RDS PostgreSQL (clinical), DynamoDB (telemetry), EKS, containerized CI/CD, ~99.99% uptime. **◆ rec = my best-practice recommendation** (correct, defensible AWS — but say *"I'd design it on…"*, never *"KOS uses…"*).

| Job | GCP (old docs) | Correct AWS | Why this, not the alternative | KOS? |
|---|---|---|---|---|
| Object storage | GCS | **S3** | Durability + native event source | ◆ |
| Object event | object-finalize→Pub/Sub | **S3 Event→EventBridge/SNS/SQS** | Native events; EventBridge routes, SQS = durable queue | ◆ |
| Ordered stream | Pub/Sub | **Kinesis Data Streams** | Ordering + replay for PPG; SNS/SQS have neither | ◆ |
| Stream processing | Dataflow/Flink | **Managed Flink (KDA)** / Flink-on-EKS | Exactly-once via checkpoints; EKS = control | ◆ |
| Fan-out / queue | Pub/Sub | **SNS + SQS (DLQ)** | Push-to-many + durable work line | ◆ |
| Clinical DB | BigQuery/Postgres | **RDS PostgreSQL (Multi-AZ)** | Joins/ACID/consistency; NOT DynamoDB | ✅ |
| Telemetry DB | Bigtable-ish | **DynamoDB** | Single-digit-ms writes at scale; NOT RDS | ✅ |
| Time-series | BQ timeseries | **Timestream** | Auto hot→cold; cheap windows; NOT Dynamo scans | ◆ |
| Warehouse | BigQuery | **Athena-on-S3** / Redshift | Athena = serverless pay-per-query; Redshift = heavy | ◆ |
| Kubernetes | GKE | **EKS** | Matches KOS | ✅ |
| Serverless container | Cloud Run | **ECS Fargate** / Lambda | Fargate = long/large; Lambda = short glue. Cloud Run≈Fargate NOT Lambda | ◆ (CI/CD ✅) |
| ML training | Vertex Training | **SageMaker Training** | Distributed + spot + registry tie-in | ◆ |
| Feature store | Vertex FS/Feast | **SageMaker Feature Store** | Online+offline = train/serve parity | ◆ |
| Model registry | Vertex Registry | **SageMaker Model Registry** | Versions + approval = FDA change-control | ◆ |
| Online inference | Vertex endpoint | **SageMaker real-time** / Serverless | Real-time=warm low-p99 (clinical); Serverless=scale-to-zero (bursty) | ◆ |
| Edge compile | — | **SageMaker Neo + IoT Greengrass** | Compile/quantize for MCU + fleet OTA | ◆ |
| Device gateway | IoT Core | **AWS IoT Core (+Greengrass)** | MQTT, device shadows, millions of devices | ◆ |
| Model monitoring | Vertex Monitoring | **SageMaker Model Monitor** | Scheduled drift → retrain | ◆ |
| Cache / WS backplane | Redis | **ElastiCache (Redis)** | Sub-ms cache + pub/sub backplane | ◆ |
| FHIR store | Healthcare API | **AWS HealthLake** | Managed FHIR, HIPAA-eligible | ◆ |
| Imaging (DICOM) | Healthcare API | **AWS HealthImaging** | Managed DICOMweb, HIPAA | ◆ |
| Keys/secrets | CMEK | **KMS + Secrets Manager** | Customer keys + rotation (HIPAA) | ◆ |
| Network isolation | VPC-SC | **VPC + PrivateLink + SG** | Traffic off public internet | ◆ |
| Audit trail | Cloud Audit Logs | **CloudTrail** | Immutable → 21 CFR Part 11 | ◆ |
| Observability | Cloud Monitoring | **CloudWatch + X-Ray** | Metrics/logs/alarms + tracing | ◆ |
| CI identity | Workload Identity Fed | **IAM Roles + OIDC** | Short-lived creds, no keys | ◆ |
| Push | FCM/APNs | **SNS Mobile Push** | Unifies FCM+APNs | ◆ |
| CDN | Cloud CDN | **CloudFront** | Edge cache | ◆ |
| Pipelines | Vertex Pipelines | **SageMaker Pipelines / Step Functions** | ML DAGs / general workflow | ◆ |
| OCR | Document AI | **Textract (+Comprehend)** | Managed OCR/forms + NLP | ◆ |
| Graph DB | Neo4j | **Neptune** / Neo4j-on-EKS | Managed graph / Cypher familiarity | ◆ |
| IaC | Terraform | **Terraform** (keep) | Cloud-agnostic | ◆ |

**The two AWS lines that prove you know KOS:** (1) "**RDS for clinical, DynamoDB for telemetry.**" (2) "**Ship only if the subject-wise hold-out passes the Clarke-grid safety bar; halt the OTA if Zone D rises.**"

---

## PART 3 — FINAL DAY PLAN (Wed→trial; §3.1 ✅ done)

| When | Main (where the hours go) | Add (small, don't skip) | Skip |
|---|---|---|---|
| **Wed (today)** | **DSA** — §8 Groups 1–2 (moving-window / signal-flavored first) | — | — |
| **Thu** | **DSA** — §8 Groups 3–4 + code review (§3D); final glance at company research | ⭐ **3 formulas by hand** — C10 MARD, C12 Bland-Altman, C13 rare-event; skim §2.6 | — |
| **Fri** | **System Design** (File 4 §0–§5.4) + **AWS** (§13 + Master §5.5) + **Master §3.2–§3.6** + **§6 shrinking** | glossary as you read | §1 math |
| **Sat** | **Master §4** (4.1–4.5) + **§2 biosignal** (use PART 0 five one-liners) + **Appendix C recall** (C10–C16) + **§7.1 + §7.2** | **timed mock + presentation aloud** + **Appendix B** | §2.5/§2.7 deep |
| **Sun (travel)** | **Light only** — one-line reminder, model spine, 5 Test-2 answers, eval metrics, Appendix B map | sleep, eat | everything heavy |

**Skipped entirely (correct, not graded):** Master §1 math (§1.2/1.5/1.6/1.7/1.8/1.9) + Appendix C2/C5–C9 — **replaced by PART 0**; §9 day-by-day (replaced); Appendix A (links); File 4 §11 Green Capex, §12 3-tier; File 3 logistics.
