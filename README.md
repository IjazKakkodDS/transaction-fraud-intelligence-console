# Real-Time Transaction Fraud Intelligence Console

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Redpanda](https://img.shields.io/badge/Redpanda-Event_streaming-FF3B00?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

**Distributed systems · Applied machine learning · Event-driven architecture · Fraud investigation**

The Fraud Intelligence Console combines transaction scoring, behavioural analysis, network intelligence and AI-assisted investigation within a single fraud operations environment. Analysts can examine individual transactions, prioritise cases across large portfolios and trace decisions through to subsequent workflow activity.

[Interactive demonstration](https://transaction-fraud-intelligence-cons.vercel.app) · [API documentation](https://fraud-console-api.onrender.com/docs) · [Architecture](#system-architecture) · [Benchmarks](#performance-benchmarks) · [Application gallery](#application-gallery) · [Quick start](#quick-start)

---

## The problem

Screening millions of transactions and investigating an individual fraud alert place different demands on a system.

Portfolio screening requires sustained processing throughput. An investigator examining a suspicious payment needs responsive access to transaction history, behavioural changes, associated accounts and the evidence behind the risk score.

A further challenge arises once an analyst reaches a decision. The institution needs a record of what the analyst reviewed, which action was taken and whether the downstream workflow completed successfully.

I built the Fraud Intelligence Console to address these requirements within a shared architecture. Transaction processing, portfolio analysis, case investigation and workflow automation operate through distinct execution paths, with PostgreSQL maintaining the underlying decision history.

## Engineering at a glance

| Transactions processed | Average throughput | Page 1,000 latency | Export duration | API restarts during export |
|:---:|:---:|:---:|:---:|:---:|
| **10,000,000** | **~1,610 tx/s** | **379 ms** | **113.63 s** | **0** |

The largest documented benchmark processed a synthetic portfolio representing **$25.095 billion in transaction value**, with zero invalid or skipped records.

During an earlier five-million-transaction experiment, the original export implementation timed out after approximately 26 minutes without returning its first byte. I separated bulk export from interactive pagination and introduced server-side cursor streaming with bounded batches.

The subsequent ten-million-transaction export returned its first byte in **6.987 milliseconds** and completed without an API restart.

[Benchmark methodology](docs/RISK_SCAN_BENCHMARKS.md) · [System overview](docs/SYSTEM_SNAPSHOT.md) · [Model documentation](docs/MODEL_CARD.md)

---

## Application overview

The console connects portfolio-level risk analysis with individual case investigation. Analysts can move from an aggregate view of transaction activity to the evidence associated with a specific payment.

<p align="center">
  <a href="docs/screenshots/01_overview_command_center.png">
    <img src="docs/screenshots/01_overview_command_center.png" width="900" alt="Fraud Intelligence Console showing portfolio risk indicators, transaction activity and investigation workflows.">
  </a>
</p>

<p align="center">
  <em>Fraud operations overview and investigation workspace.</em>
</p>

[Open the full-size interface](docs/screenshots/01_overview_command_center.png) · [Explore the application gallery](#application-gallery)

## System architecture

I separated transaction intake, scoring, investigation and portfolio processing so that computationally expensive operations could execute independently of interactive analyst requests.

FastAPI provides the service interface. Redpanda carries events between processing components, PostgreSQL persists transaction and investigation records, and Redis supports fast state access.

Separate consumers handle transaction scoring and AI-assisted investigation. The frontend provides a common workspace for reviewing the resulting evidence and recording analyst decisions.

<details>
<summary><strong>View end-to-end system architecture</strong></summary>

<p align="center">
  <a href="docs/architecture/01_system_at_a_glance.svg">
    <img src="docs/architecture/01_system_at_a_glance.svg" width="800" alt="Fraud Intelligence Console architecture covering transaction ingestion, scoring, event streaming, investigation and persistence.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/01_system_at_a_glance.svg)

</details>

<details>
<summary><strong>View transaction intake and scoring architecture</strong></summary>

<p align="center">
  <a href="docs/architecture/02_scoring_architecture.svg">
    <img src="docs/architecture/02_scoring_architecture.svg" width="800" alt="Transaction submission, input validation, feature extraction, risk scoring and case creation.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/02_scoring_architecture.svg)

</details>

<details>
<summary><strong>View analyst investigation and decision workflow</strong></summary>

<p align="center">
  <a href="docs/architecture/03_intelligence_pipeline.svg">
    <img src="docs/architecture/03_intelligence_pipeline.svg" width="800" alt="Analyst review queue, case evidence, investigation, verdict capture and workflow dispatch.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/03_intelligence_pipeline.svg)

</details>

<details>
<summary><strong>View AI-assisted investigation architecture</strong></summary>

<p align="center">
  <a href="docs/architecture/04_case_lifecycle.svg">
    <img src="docs/architecture/04_case_lifecycle.svg" width="800" alt="Evidence assembly, language model inference, response validation, failure handling and independent analyst review.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/04_case_lifecycle.svg)

</details>

<details>
<summary><strong>View portfolio risk processing architecture</strong></summary>

<p align="center">
  <a href="docs/architecture/05_risk_scan_pipeline.svg">
    <img src="docs/architecture/05_risk_scan_pipeline.svg" width="800" alt="Asynchronous portfolio ingestion, batched scoring, persistence, indexed retrieval, streaming export and case promotion.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/05_risk_scan_pipeline.svg)

</details>

<details>
<summary><strong>View workflow automation and audit architecture</strong></summary>

<p align="center">
  <a href="docs/architecture/07_workflow_automation_audit.svg">
    <img src="docs/architecture/07_workflow_automation_audit.svg" width="800" alt="Analyst verdict, n8n workflow dispatch, callback handling, event persistence and reliability monitoring.">
  </a>
</p>

[Open the full-size diagram](docs/architecture/07_workflow_automation_audit.svg)

</details>

---

## Fraud scoring architecture

The significance of a transaction depends on its context.

A large payment may be routine for one account and highly unusual for another. Several individually unremarkable transfers may also reveal a coordinated pattern when examined through shared devices and counterparties.

The scoring engine combines predictive modelling with explicit controls, behavioural indicators and relationships between entities.

| Component | Risk assessment | Implementation |
|---|---|---|
| Predictive model | How unusual is the transaction given its characteristics? | XGBoost classification |
| Rule controls | Does the transaction breach an explicit risk condition? | Configurable transaction and payment rules |
| Behavioural analysis | Has the account departed from its established activity? | Entity-level amount, velocity and spending indicators |
| Graph intelligence | Is the transaction connected to suspicious activity across other entities? | Shared devices, counterparty concentration and network patterns |
| Contextual enrichment | Do additional banking signals increase the level of concern? | Device trust, geographic distance, failed attempts and payment history |

### Predictive model

The reference classifier uses gradient-boosted decision trees trained on synthetic transaction data. Its output contributes to a broader risk assessment alongside deterministic rules and contextual indicators.

I selected a tree-based model to capture interactions between transaction characteristics while retaining access to individual feature contributions through TreeSHAP.

<details>
<summary><strong>View model features and training configuration</strong></summary>

| Feature | Description |
|---|---|
| `amount` | Transaction amount |
| `is_high_amount` | Transaction exceeds the configured amount threshold |
| `is_night_transaction` | Transaction occurs between 00:00 and 05:59 UTC |
| `is_international` | Transaction originates outside the registered domestic region |
| `is_high_risk_payment_method` | Payment method belongs to a configured risk category |
| `is_high_risk_country` | Transaction involves a configured higher-risk jurisdiction |
| `is_high_risk_merchant_category` | Merchant category belongs to a configured risk set |
| `has_device_id` | Device identifier is available |
| `is_mobile_device` | Transaction originates from a mobile device |

| Model parameter | Configuration |
|---|---|
| Estimator | XGBClassifier |
| Model family | Gradient-boosted decision trees |
| Predictive features | 9 |
| Training data | Synthetic transactions |
| Random state | 42 |
| Model artefact | `saved_models/fraud_model.pkl` |
| Approximate artefact size | 106 KB |

The fitted model is included in the repository. The model card documents feature definitions, training configuration and artefact verification.

[Model card](docs/MODEL_CARD.md)

</details>

### Risk score composition

The default configuration assigns a weight of 0.60 to the XGBoost class prediction and 0.40 to the deterministic rule flag. Both inputs are binary.

```python
base_score = 0.60 * model_prediction + 0.40 * rule_flag
```

For each transaction, the scoring engine adds contextual, behavioural and graph indicators and caps the final score at 1.0.

```python
risk_score = min(
    1.0,
    base_score + rich_boost + behavioural_boost + graph_boost
)
```

The score ranks transactions for investigation. Estimating the probability of fraud would require separate calibration against observed transaction outcomes.

[Model inference](src/models/predict.py) · [Scoring logic](src/triage/investigator.py) · [Default thresholds](src/config/config.py)

### Transaction decisions

| Risk score | Recommendation | Operational interpretation |
|---|---|---|
| Below 0.30 | `APPROVE` | Lower-risk transaction |
| 0.30 to below 0.70 | `REVIEW` | Further investigation warranted |
| 0.70 and above | `BLOCK` | Elevated risk requiring intervention |

These recommendations guide investigation. Analysts retain responsibility for reviewing the evidence and recording a verdict.

The appropriate operating thresholds depend on fraud losses, investigation capacity, false-positive costs and the consequences of interrupting legitimate payments.

---

## Behavioural and network intelligence

A transaction can fall within conventional risk thresholds while representing a significant departure from an account's previous behaviour.

The console evaluates transaction-level evidence alongside account activity and relationships between entities.

| Investigation scenario | Relevant evidence |
|---|---|
| Unusual spending activity | Amount deviation, balance changes and historical spending behaviour |
| Rapid transaction activity | Velocity deviation and payment frequency |
| Account takeover indicators | New devices, unfamiliar locations and changes in payment behaviour |
| Shared-device activity | Device reuse across multiple accounts |
| Potential mule accounts | Concentration of incoming transfers from multiple counterparties |
| Distribution networks | Outgoing transfers across multiple recipients |

### Graph-based investigation

An account receiving transfers from several unrelated counterparties may warrant investigation even when each individual payment appears ordinary.

The graph component examines relationships between accounts, devices and counterparties. It identifies patterns including concentrated incoming transfers, distributed outgoing transfers and cross-account device reuse.

These indicators provide additional evidence for investigation. Establishing whether an account is involved in fraudulent activity requires further review.

<details>
<summary><strong>View behavioural and graph indicators</strong></summary>

| Indicator | Interpretation |
|---|---|
| `BEHAVIOURAL_AMOUNT_DEVIATION` | Transaction amount departs from the entity's historical pattern |
| `BEHAVIOURAL_VELOCITY_DEVIATION` | Transaction frequency departs from established activity |
| `BEHAVIOURAL_PROFILE_SHIFT` | Multiple changes in account behaviour |
| `MULE_FAN_IN_PATTERN` | Incoming activity concentrated across several sending entities |
| `MULE_FAN_OUT_PATTERN` | Outgoing activity distributed across multiple recipients |

Controlled simulations cover five fraud scenarios.

- Transaction velocity manipulation
- Amount structuring
- Geographic dispersion
- Device rotation
- Coordinated mule-network activity

These simulations examine the response of implemented controls to deliberately constructed patterns. Estimating detection effectiveness requires labelled outcomes and representative evaluation data.

</details>

---

## Analyst investigation

A fraud score establishes a starting point for investigation. The analyst still needs to determine which signals contributed to the assessment, whether legitimate explanations exist and what action the evidence supports.

The Case Dossier consolidates transaction information, predictive explanations, behavioural indicators and network relationships within an individual investigation record.

<p align="center">
  <a href="docs/screenshots/06_case_dossier_evidence.png">
    <img src="docs/screenshots/06_case_dossier_evidence.png" width="850" alt="Individual fraud case dossier showing transaction evidence, model signals, behavioural indicators and network relationships.">
  </a>
</p>

<p align="center">
  <em>Individual transaction investigation and supporting evidence.</em>
</p>

[Open the full-size case dossier](docs/screenshots/06_case_dossier_evidence.png)

### Model explainability

The explanation service uses TreeSHAP to identify how individual features contribute to the XGBoost prediction.

```http
GET /cases/{id}/explain
```

The analyst can examine the predictive contribution of each feature alongside rule-based decisions and additional risk indicators.

Presenting these separately makes it possible to distinguish the model's assessment from subsequent adjustments introduced by other components.

### AI-assisted investigation

The investigation service assembles the available case evidence and uses a locally hosted language model through Ollama to prepare a structured investigation brief.

The brief covers relevant risk factors, mitigating evidence, triggered controls and suggested areas for further investigation.

Each investigation record retains the configuration associated with its generation. Failed attempts produce a persistent failure state that the analyst can inspect.

<details>
<summary><strong>View AI investigation interface</strong></summary>

<p align="center">
  <a href="docs/screenshots/07_ai_investigation_panel.png">
    <img src="docs/screenshots/07_ai_investigation_panel.png" width="800" alt="AI-assisted investigation brief presenting supporting evidence, risk factors, mitigating considerations and recommendations.">
  </a>
</p>

[Open the full-size investigation panel](docs/screenshots/07_ai_investigation_panel.png)

</details>

### Analyst decisions and audit history

The investigator reviews the available evidence and records a formal verdict.

The system persists investigation records, analyst decisions and subsequent workflow events so that another reviewer can reconstruct how a case progressed.

| Stage | Recorded information |
|---|---|
| Transaction assessment | Transaction attributes, risk score, recommendation and reason codes |
| Investigation | Supporting evidence, model contributions and advisory output |
| Analyst review | Verdict and associated decision information |
| Workflow dispatch | Downstream automation request |
| Workflow confirmation | Callback event and recorded outcome |
| Reliability monitoring | Workflow completion, failures and outstanding callbacks |

---

## Portfolio risk analysis

The portfolio processing service evaluates transaction files asynchronously. It processes records in batches, persists individual assessments and maintains aggregate counts as the scan progresses.

Analysts can resume a previous scan, filter results by priority, inspect individual transactions and promote selected records into the investigation workflow.

### Investigation priorities

| Priority | Interpretation |
|---|---|
| **P0** | Critical priority |
| **P1** | High priority |
| **P2** | Intermediate priority |
| **P3** | Lower priority |

Portfolio priorities determine the order in which transactions can be examined. Transaction recommendations and analyst verdicts remain separate parts of the decision process.

### Priority distribution across experiments

| Synthetic portfolio | Transactions | P0 and P1 | P2 | P3 |
|---|---:|---:|---:|---:|
| Legacy transaction sample | 10,000 | 24.59% | 0.00% | 75.41% |
| Enriched banking sample | 10,000 | 24.55% | 5.33% | 70.12% |
| Five-million benchmark | 5,000,000 | 24.45% | 0.00% | 75.55% |
| Ten-million benchmark | 10,000,000 | 84.20% | 0.00% | 15.80% |

The five-million-transaction run assigned 1,222,251 transactions to the two highest priority tiers. The ten-million-transaction run produced a substantially different distribution, with 8,420,051 transactions assigned to P1.

This variation has important implications for investigation capacity. A system may sustain the required scoring throughput while generating a volume of alerts that exceeds the available analyst capacity.

Threshold selection therefore needs to account for portfolio composition, investigation costs and the number of cases that can realistically be reviewed.

<details>
<summary><strong>View transaction counts by priority tier</strong></summary>

| Portfolio | P0 | P1 | P2 | P3 |
|---|---:|---:|---:|---:|
| 10K legacy | 1,546 | 913 | 0 | 7,541 |
| 10K enriched | 2,080 | 375 | 533 | 7,012 |
| 5M | 749,839 | 472,412 | 0 | 3,777,749 |
| 10M | 0 | 8,420,051 | 0 | 1,579,949 |

The priority distributions describe the routing behaviour of the scoring system against controlled synthetic inputs.

They do not establish recall, precision, fraud prevalence or financial savings.

</details>

[Portfolio benchmark evidence](docs/RISK_SCAN_BENCHMARKS.md)

---

## Performance benchmarks

I evaluated the portfolio processing architecture across progressively larger transaction volumes, examining ingestion, scoring, data retrieval, export performance and service stability.

The largest completed experiment processed ten million synthetic transactions.

### Processing performance

| Metric | Observed result |
|---|---:|
| Transactions submitted | 10,000,000 |
| Transactions processed | **10,000,000** |
| Invalid transactions | 0 |
| Skipped transactions | 0 |
| Processing duration | ~103 min 35 s |
| Average throughput | **~1,610 transactions/s** |
| Aggregate transaction value | $25,095,000,000 |
| Transaction value assigned to P1 | $24,455,516,419 |
| Asynchronous upload acceptance | 5.79 s |

### Data retrieval

| Operation | Observed response time |
|---|---:|
| Portfolio summary | 8 ms |
| First results page | 676 ms |
| Second results page | 247 ms |
| Results page 1,000 | **379 ms** |
| P1 filter, 8,420,051 matching records | 4.188 s |
| P3 filter, 1,579,949 matching records | 604 ms |

### Streaming export

| Metric | Observed result |
|---|---:|
| Exported transactions | 10,000,000 |
| CSV lines, including header | 10,000,001 |
| Downloaded bytes | 1,718,562,740 |
| Export size | **~1.60 GiB** |
| Time to first byte | **6.987 ms** |
| Complete export duration | **113.63 s** |
| API restarts during export | 0 |
| Out-of-memory termination | No |

<details>
<summary><strong>View benchmark methodology and runtime configuration</strong></summary>

The benchmark used a locally hosted Docker environment and a controlled synthetic transaction portfolio.

| Parameter | Configuration |
|---|---|
| Processing mode | Asynchronous portfolio scan |
| Input format | CSV |
| Input size | 754,587,572 bytes |
| Transaction volume | 10,000,000 |
| Processing batch size | 2,000 |
| Result persistence | PostgreSQL |
| Result retrieval | Indexed server-side pagination |
| Export | Server-side cursor streaming |
| In-memory duplicate tracking | Disabled for the synthetic benchmark |
| Transaction identifiers | Unique synthetic identifiers |

The benchmark configuration included:

```dotenv
RISK_SCAN_MAX_ROWS=10000000
RISK_SCAN_CHUNK_SIZE=2000
RISK_SCAN_ENABLE_IN_MEMORY_DEDUP=false
```

In-memory duplicate tracking was disabled because the benchmark generator supplied unique transaction identifiers. Maintaining an in-memory set across the entire portfolio would otherwise increase memory consumption with transaction volume.

Production ingestion would require a durable duplicate-detection strategy appropriate to the transaction source and delivery guarantees.

The reported response times are individual observations from the documented environment. They exclude conclusions about sustained concurrent-user performance, tail latency and production service-level objectives.

</details>

[Complete benchmark report](docs/RISK_SCAN_BENCHMARKS.md)

---

## Engineering decisions

### Separating portfolio export from interactive pagination

The original export implementation reused the same retrieval logic as the analyst interface.

At five million transactions, the export ran for approximately 26 minutes and 55 seconds without returning its first byte. The API restarted during the attempt.

I introduced a dedicated export path using a PostgreSQL server-side cursor and a bounded iterator. The API streams successive batches to the client without materialising the entire result set in application memory.

| Experiment | Export behaviour | Outcome |
|---|---|---|
| 5M, original implementation | Pagination-based retrieval | Timed out before first byte |
| 5M, revised implementation | Server-side cursor streaming | Completed in 61.46 s |
| 7.5M | Streaming export | Completed in 98.64 s |
| 10M | Streaming export | Completed in 113.63 s |

This change allowed interactive queries and bulk exports to use retrieval strategies suited to their respective workloads.

### Designing indexes around analyst queries

At 7.5 million transactions, retrieving ordered results required the database to examine and sort large numbers of records.

I introduced composite indexes aligned with the scan identifier, priority filter and risk ordering used by the interface.

```sql
(scan_id, risk_score DESC NULLS LAST, row_number ASC)

(scan_id, tier, risk_score DESC NULLS LAST, row_number ASC)
```

The first supports ordered retrieval within a portfolio. The second supports the same ordering when an analyst selects a particular risk tier.

The subsequent ten-million-transaction experiment retrieved page 1,000 in 379 milliseconds.

The high-priority filter remained more expensive because it matched over eight million records. This is an area for further query optimisation.

### Maintaining incremental portfolio statistics

An earlier implementation recalculated priority counts by repeatedly scanning previously processed rows.

At 500,000 transactions, this introduced substantial repeated work as each additional batch increased the number of records examined.

I replaced the repeated aggregation with running counters updated during batch processing. The portfolio summary can then retrieve the accumulated state directly.

### Separating scoring from AI inference

Transaction assessment and language model inference have different computational requirements and failure characteristics.

The asynchronous architecture assigns these responsibilities to separate consumers. A delayed or unavailable language model can leave an investigation brief incomplete while preserving the transaction assessment and existing case evidence.

The investigation service records failures explicitly, allowing an analyst to distinguish an incomplete investigation from a completed assessment.

### Verifying downstream workflow completion

Successfully dispatching an automation request establishes that an action was requested. It leaves the outcome unresolved.

The workflow integration records callback events in PostgreSQL. Reliability monitoring uses those events to identify completed actions, failures and outstanding confirmations.

<details>
<summary><strong>View the engineering changes across benchmark scales</strong></summary>

| Scale | Observed constraint | Engineering response |
|---|---|---|
| 500K | Repeated aggregation increased processing cost | Incremental priority counters |
| 2.5M | PostgreSQL table bloat and export buffering affected performance | Database space reclamation and streaming responses |
| 5M | Export timed out before the first byte | Dedicated server-side cursor export |
| 7.5M | Large result sets required expensive sorting | Composite ordered indexes |
| 7.5M | In-memory duplicate tracking increased with portfolio size | Configurable duplicate tracking for controlled benchmarks |
| 10M | End-to-end verification of processing, retrieval and export | Completed full portfolio benchmark |
| AI inference failure | Incomplete investigation attempts lacked sufficient visibility | Persistent investigation failure records |
| Workflow dispatch | Downstream completion could not be established from dispatch alone | Callback persistence and reliability monitoring |

[Detailed engineering case study](docs/PORTFOLIO_CASE_STUDY.md)

</details>

---

## Event processing and workflow automation

The local deployment uses Redpanda as a Kafka-compatible event broker. Dedicated consumers process scoring requests and investigation activity independently.

| Event topic | Responsibility |
|---|---|
| `transactions.raw` | Incoming transaction events |
| `transactions.scored` | Completed scoring results |
| `cases.created` | Newly created investigation cases |
| `cases.investigate` | Investigation requests |

The scoring service supports synchronous and asynchronous execution through configuration.

In synchronous mode, the API calculates and returns the transaction assessment directly. In asynchronous mode, the scoring consumer processes submitted events independently.

The investigation consumer handles advisory generation, while n8n coordinates downstream workflow activity through webhook dispatch and callbacks.

<details>
<summary><strong>View workflow events and reliability monitoring</strong></summary>

<p align="center">
  <a href="docs/screenshots/11_workflow_events_audit_trail.png">
    <img src="docs/screenshots/11_workflow_events_audit_trail.png" width="800" alt="Workflow event history showing dispatch activity and downstream callback records.">
  </a>
</p>

[Open the full-size workflow history](docs/screenshots/11_workflow_events_audit_trail.png)

<p align="center">
  <a href="docs/screenshots/12_reliability_metrics_center.png">
    <img src="docs/screenshots/12_reliability_metrics_center.png" width="800" alt="Reliability monitoring interface showing workflow outcomes and service activity.">
  </a>
</p>

[Open the full-size reliability view](docs/screenshots/12_reliability_metrics_center.png)

</details>

---

## Testing and reliability

The documented release assessment covers repository integrity, model availability, frontend compilation and browser-based investigation workflows.

| Verification | Recorded result |
|---|---:|
| Release readiness checks | **40 / 40 passed** |
| Playwright end-to-end checks | **11 / 11 passed** |
| Frontend TypeScript build | Passed |
| Model artefact checksum | Verified |
| Ten-million-row processing | Completed |
| Ten-million-row streaming export | Completed |

<details>
<summary><strong>View validation commands and prerequisites</strong></summary>

**Release readiness**

Run from the repository root.

```bash
python scripts/verify_release_readiness.py
```

The release readiness script performs local inspection without initiating portfolio scans or language model inference.

**Frontend compilation**

```bash
cd fraud-console
npm run build
```

**End-to-end browser testing**

Start the required application services before running the browser tests.

From the `fraud-console` directory:

```bash
npx playwright install chromium
npm run test:e2e
```

The recorded end-to-end assessment used headless Chromium against a running application stack.

**Service health**

```bash
curl http://localhost:8000/health
curl http://localhost:8000/health/detailed
```

The detailed health response depends on which services are enabled in the deployment environment.

</details>

[ML operations and readiness assessment](docs/MLOPS_READINESS.md)

---

## Application gallery

The following views cover the analyst workflow from transaction intake through investigation, decision recording and operational monitoring.

<details>
<summary><strong>01. Fraud operations overview</strong></summary>

<p align="center">
  <img src="docs/screenshots/01_overview_command_center.png" width="820" alt="Fraud operations command centre and portfolio overview.">
</p>

[Open full-size screenshot](docs/screenshots/01_overview_command_center.png)

</details>

<details>
<summary><strong>02. Portfolio risk dashboard</strong></summary>

<p align="center">
  <img src="docs/screenshots/02_risk_command_dashboard.png" width="820" alt="Portfolio risk dashboard displaying aggregate risk indicators and transaction activity.">
</p>

[Open full-size screenshot](docs/screenshots/02_risk_command_dashboard.png)

</details>

<details>
<summary><strong>03. Transaction intake</strong></summary>

<p align="center">
  <img src="docs/screenshots/03_transaction_intake.png" width="820" alt="Transaction intake form for submitting payment and account information.">
</p>

[Open full-size screenshot](docs/screenshots/03_transaction_intake.png)

</details>

<details>
<summary><strong>04. Scoring results and investigation handoff</strong></summary>

<p align="center">
  <img src="docs/screenshots/04_scoring_result_handoff.png" width="820" alt="Transaction scoring result with risk indicators and investigation handoff.">
</p>

[Open full-size screenshot](docs/screenshots/04_scoring_result_handoff.png)

</details>

<details>
<summary><strong>05. Analyst review queue</strong></summary>

<p align="center">
  <img src="docs/screenshots/05_review_queue_prioritization.png" width="820" alt="Analyst review queue showing transaction prioritisation and case filters.">
</p>

[Open full-size screenshot](docs/screenshots/05_review_queue_prioritization.png)

</details>

<details>
<summary><strong>06. Case dossier and supporting evidence</strong></summary>

<p align="center">
  <img src="docs/screenshots/06_case_dossier_evidence.png" width="820" alt="Case dossier showing the evidence associated with an individual fraud assessment.">
</p>

[Open full-size screenshot](docs/screenshots/06_case_dossier_evidence.png)

</details>

<details>
<summary><strong>07. AI-assisted investigation</strong></summary>

<p align="center">
  <img src="docs/screenshots/07_ai_investigation_panel.png" width="820" alt="AI investigation panel showing a structured advisory brief.">
</p>

[Open full-size screenshot](docs/screenshots/07_ai_investigation_panel.png)

</details>

<details>
<summary><strong>08. Analyst verdict</strong></summary>

<p align="center">
  <img src="docs/screenshots/08_analyst_verdict_panel.png" width="820" alt="Analyst verdict interface for recording investigation outcomes.">
</p>

[Open full-size screenshot](docs/screenshots/08_analyst_verdict_panel.png)

</details>

<details>
<summary><strong>09. Case history and audit trail</strong></summary>

<p align="center">
  <img src="docs/screenshots/09_case_workflow_audit_trail.png" width="820" alt="Case history showing investigation activity and recorded workflow events.">
</p>

[Open full-size screenshot](docs/screenshots/09_case_workflow_audit_trail.png)

</details>

<details>
<summary><strong>10. False-positive investigation</strong></summary>

<p align="center">
  <img src="docs/screenshots/10_false_positive_review_case.png" width="820" alt="Review of a transaction assessed as a false positive by an analyst.">
</p>

[Open full-size screenshot](docs/screenshots/10_false_positive_review_case.png)

</details>

<details>
<summary><strong>11. Workflow events</strong></summary>

<p align="center">
  <img src="docs/screenshots/11_workflow_events_audit_trail.png" width="820" alt="Workflow event records showing automation dispatch and callbacks.">
</p>

[Open full-size screenshot](docs/screenshots/11_workflow_events_audit_trail.png)

</details>

<details>
<summary><strong>12. Reliability monitoring</strong></summary>

<p align="center">
  <img src="docs/screenshots/12_reliability_metrics_center.png" width="820" alt="Operational monitoring interface showing workflow reliability and system activity.">
</p>

[Open full-size screenshot](docs/screenshots/12_reliability_metrics_center.png)

</details>

---

## Deployment architecture

The console supports two deployment configurations. The hosted environment provides access to the analyst experience, while the local Docker environment supports the complete event-driven architecture.

| Capability | Hosted demonstration | Local deployment |
|---|:---:|:---:|
| Transaction scoring | Yes | Yes |
| Analyst review queue | Yes | Yes |
| Case investigation | Yes | Yes |
| Verdict capture | Yes | Yes |
| Portfolio processing | Limited volume | Configurable |
| Kafka-compatible event processing | No | Yes |
| Local language model inference | No | Yes |
| n8n workflow automation | No | Yes |

### Interactive demonstration

[Open the Fraud Intelligence Console](https://transaction-fraud-intelligence-cons.vercel.app) · [Explore the API](https://fraud-console-api.onrender.com/docs)

The hosted environment uses Vercel, Render and Neon PostgreSQL. It runs in synchronous scoring mode and supports investigation using controlled synthetic transaction data.

Kafka, Ollama and n8n are excluded from this deployment configuration. Their availability in the detailed health response reflects the selected runtime.

The ten-million-transaction benchmark was conducted in the local environment.

<details>
<summary><strong>View local services and engineering stack</strong></summary>

| Component | Technology | Responsibility |
|---|---|---|
| Application interface | Next.js 16, React 19, TypeScript | Transaction submission and analyst investigation |
| Interface components | Tailwind CSS, TanStack Query, Recharts | Presentation, server state and visual analysis |
| API | FastAPI, Pydantic, Uvicorn | Request validation and service orchestration |
| Database | PostgreSQL 16 | Transaction, case and workflow persistence |
| Data access | SQLAlchemy, Alembic | Database operations and schema migrations |
| Cache | Redis 7 | Fast state access and supporting controls |
| Event broker | Redpanda | Kafka-compatible event processing |
| Scoring consumer | Python, kafka-python | Asynchronous transaction assessment |
| Investigation consumer | Python, Ollama | AI-assisted investigation |
| Machine learning | XGBoost, scikit-learn | Predictive fraud scoring |
| Explainability | TreeSHAP | Individual feature contributions |
| Workflow automation | n8n | Downstream workflow execution and callbacks |
| Browser testing | Playwright | End-to-end application verification |
| Containerisation | Docker Compose | Local service orchestration |

</details>

---

## Quick start

The following instructions describe the local evaluation environment for authorised use under the repository licence.

### Prerequisites

- Docker Desktop or Docker Engine with Docker Compose
- Python 3.11 or later
- Node.js 20.9.0 or later
- npm
- Ollama for local AI-assisted investigation

The fitted XGBoost model is included in the repository. Initial execution does not require a separate training run.

<details>
<summary><strong>1. Clone the repository and configure the environment</strong></summary>

```bash
git clone https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console.git
cd transaction-fraud-intelligence-console
```

Create a local `.env` file from the supplied template if one does not already exist.

**Windows PowerShell**

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

**Linux and macOS**

```bash
test -f .env || cp .env.example .env
```

The Docker configuration uses the PostgreSQL service name `postgres` and the internal Redpanda broker address `redpanda:29092`.

Review the database connection, scoring configuration and optional service settings in `.env` before starting the application.

Keep credentials and environment-specific configuration outside version control.

</details>

<details>
<summary><strong>2. Start the backend services</strong></summary>

Run from the repository root.

```bash
docker compose up -d --build
docker compose run --rm api alembic upgrade head
```

Inspect the running services.

```bash
docker compose ps
```

Check API availability.

```bash
curl http://localhost:8000/health
curl http://localhost:8000/health/detailed
```

[Local API documentation](http://localhost:8000/docs)

</details>

<details>
<summary><strong>3. Start the frontend</strong></summary>

Open a separate terminal from the repository root.

```bash
cd fraud-console
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

</details>

<details>
<summary><strong>4. Create example investigation cases</strong></summary>

Select **Launch Guided Investigation** from the application home page.

Alternatively, run the case generation script from the repository root with the API available.

```bash
python -m pip install requests
python scripts/seed_review_cases.py
```

The script creates two example cases covering an existing false-positive verdict and an elevated-risk transaction awaiting review.

</details>

<details>
<summary><strong>5. Configure asynchronous transaction processing</strong></summary>

The supplied environment template enables synchronous scoring by default.

```dotenv
SYNC_SCORING_ENABLED=true
```

To use the scoring consumer as the primary transaction scoring path, configure:

```dotenv
SYNC_SCORING_ENABLED=false
KAFKA_BOOTSTRAP_SERVERS=redpanda:29092
```

Recreate the affected services after changing the configuration.

```bash
docker compose up -d --force-recreate api scoring-consumer
```

Confirm broker and consumer availability before submitting transactions for asynchronous processing.

</details>

<details>
<summary><strong>6. Configure local AI-assisted investigation</strong></summary>

Install Ollama on the host and obtain the model configured in `.env`.

```bash
ollama pull mistral:latest
```

The supplied configuration uses:

```dotenv
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=mistral:latest
OLLAMA_TIMEOUT=300
```

Ensure the Ollama service is running and reachable from the investigation consumer.

Docker installations on Linux may require additional host networking configuration.

The core scoring and analyst review workflows remain available when local inference is unavailable.

</details>

<details>
<summary><strong>7. Review portfolio processing configuration</strong></summary>

The supplied environment template uses conservative limits for local evaluation.

```dotenv
RISK_SCAN_MAX_ROWS=50000
RISK_SCAN_CHUNK_SIZE=2000
RISK_SCAN_EXPORT_BATCH_SIZE=10000
RISK_SCAN_ENABLE_IN_MEMORY_DEDUP=true
```

The ten-million-transaction experiment used a separate benchmark configuration and synthetic transaction identifiers with guaranteed uniqueness.

Review available database storage, memory, transaction uniqueness and processing requirements before increasing portfolio limits.

[Benchmark configuration and experimental conditions](docs/RISK_SCAN_BENCHMARKS.md)

</details>

---

## Technical documentation

| Documentation | Contents |
|---|---|
| [System overview](docs/SYSTEM_SNAPSHOT.md) | Architecture, application capabilities and operational boundaries |
| [Engineering case study](docs/PORTFOLIO_CASE_STUDY.md) | Engineering decisions, implementation challenges and measured outcomes |
| [Portfolio benchmarks](docs/RISK_SCAN_BENCHMARKS.md) | Processing methodology, performance measurements and scalability investigations |
| [Model card](docs/MODEL_CARD.md) | Predictive model, training configuration, feature definitions and artefact verification |
| [ML operations](docs/MLOPS_READINESS.md) | Model lifecycle, validation controls and operational readiness |

---

## Engineering roadmap

The next engineering priorities concern the financial consequences of fraud decisions, the reliability of distributed processing and the capacity of investigation teams.

| Engineering objective | Planned development |
|---|---|
| **Cost-sensitive fraud assessment** | Incorporate transaction value, expected fraud loss, investigation cost and customer friction into decision thresholds. |
| **Model evaluation** | Evaluate precision-recall behaviour, probability calibration and detection performance against representative labelled outcomes. |
| **Investigation capacity** | Examine priority thresholds against analyst availability, queue growth and case resolution times. |
| **Temporal validation** | Evaluate model performance across successive transaction periods and changing fraud patterns. |
| **Graph intelligence** | Extend network analysis to time-dependent account relationships and coordinated transaction sequences. |
| **Distributed reliability** | Strengthen durable deduplication, replay handling, consumer recovery and delivery guarantees. |
| **Database performance** | Optimise high-cardinality filtering, portfolio retention and retrieval across concurrent workloads. |
| **Operational monitoring** | Measure end-to-end latency, consumer lag, queue depth and workflow completion under sustained load. |
| **Model governance** | Establish model version comparisons, approval controls, performance monitoring and rollback procedures. |

## System boundaries

The Fraud Intelligence Console supports transaction assessment, portfolio screening, investigation and workflow analysis using synthetic financial data.

The documented benchmarks establish processing and retrieval performance within the tested environment. Assessing fraud detection effectiveness requires representative labelled transactions, temporal evaluation and institution-specific cost assumptions.

Aggregate transaction values represent the value of transactions processed. They do not represent confirmed fraud losses, recoveries or prevented losses.

AI-generated investigation briefs provide advisory context. Analysts retain responsibility for interpreting the evidence and recording decisions.

Institutional deployment would additionally require access controls, data protection, model validation, operational resilience testing and integration with the institution's payment and investigation infrastructure.

---

## Licence

Copyright © 2026 Ijaz Kakkod. All rights reserved.

The source code is available for inspection and technical evaluation under the terms of the repository licence.

Copying, modification, redistribution, hosting, deployment, sublicensing, incorporation or other use requires prior written permission from the copyright holder, subject to the terms of the licence.

[View licence](LICENSE)

---

## Author

**Ijaz Kakkod**  
AI/ML Systems Engineer

Applied AI · Machine Learning Infrastructure · Distributed Systems · Quantitative Modelling

[GitHub](https://github.com/IjazKakkodDS) · [Engineering Portfolio](https://github.com/IjazKakkodDS/IjazKakkodDS)
