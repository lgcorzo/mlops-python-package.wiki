---
iso_doc_type: "Description"
iso_viewpoint: "ArchitectureDescription"
type: "architecture"
title: "Master Wiki Index — ISO Architecture Description"
description: "Master index of the MLOps Python Package documentation under ISO/IEC/IEEE 42010:2022 and 15289:2019 standards."
tags: ["iso42010", "iso15289", "index", "architecture_description"]
timestamp: "2026-10-01T17:50:00Z"
generated: "agent:wiki-iso-documentation-standard"
verified: "true"
last_verified_commit: "073b5fd"
---

# Master Documentation Index — MLOps Python Package

> **Standards Compliance**: [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74428.html) (Architecture Descriptions) & [ISO/IEC/IEEE 15289:2019](https://www.iso.org/standard/72242.html) (Life Cycle Information Items).

---

## 📌 Navigation & Entry Points

- [Home](Home) · [Glossary](GLOSSARY) · [Documentation Guide](README) · [Sidebar](_Sidebar)

---

## 1. Stakeholder Perspectives & Concerns Matrix (ISO 42010)

| Stakeholder Persona | Primary Concerns | Framing ISO Viewpoint | Governed Wiki Document |
| :--- | :--- | :--- | :--- |
| **Lead Data Scientist** | Model accuracy, baseline comparison, SHAP feature attributions | ContextView & ComponentView | [Business Context](business_context), [Lifecycle Jobs](agent_specifications) |
| **MLOps Engineer** | CI/CD pipelines, experiment tracking, model registry promotion | ComponentView & SequenceView | [Tactical Design](tactical_design), [Runtime Sequences](runtime_sequences) |
| **Security & Compliance Auditor** | Model integrity, input sanitization, EU AI Act conformity | SecurityView & QualityView | [Security Architecture](security_architecture), [Compliance Audit](compliance_audit) |
| **Platform / DevOps Engineer**| Kafka streaming latency, Docker deployment, resource quotas | DeploymentView & Operations | [Infrastructure Adapters](infrastructure_adapters), [Production Operations](production_operations) |

---

## 2. Architecture Viewpoints (ISO 42010)

| Viewpoint | Document | Description |
|:---|:---|:---|
| **ContextView** | [Business Context](business_context) | Business justification, ROI model, KPIs, and ML lifecycle stages. |
| **ContextView** | [Strategic Design](strategic_design) | C4 Level 1-2, Onion Architecture, Bounded Contexts. |
| **ComponentView** | [Tactical Design](tactical_design) | C4 Level 3 Component diagram, design patterns (Strategy, Factory, Singleton). |
| **ComponentView** | [Lifecycle Job Specs](agent_specifications) | Specification of all 6 jobs (`base.Job`, Training, Tuning, Eval, Explain, Infer, Promote). |
| **SequenceView** | [Runtime Sequences](runtime_sequences) | 4 comprehensive Mermaid execution sequences for batch and streaming pipelines. |
| **ComponentView** | [Data Model & Contracts](mission_data_model) | Pandera schemas, Parquet lineage, Kafka JSON payload contracts. |
| **ComponentView** | [Infrastructure Adapters](infrastructure_adapters) | MLflow Tracking Server, MinIO/S3, Confluent Kafka, DVC, Logging/Alerts. |

---

## 3. Security & Governance (ISO 42010 SecurityView & Policies)

| Topic | Document | Description |
|:---|:---|:---|
| **SecurityView** | [Security Architecture](security_architecture) | STRIDE threat model, cryptographic model signing, rate limiting, DoS protection. |
| **Policy** | [HITL Governance](hitl_governance) | 4-Vertex Human-in-the-Loop governance mesh & promotion threshold verification. |
| **Policy** | [Verification Triad](verification_triad) | Logical, Architectural, and Security quality gates. |
| **Report** | [Compliance & Audit](compliance_audit) | EU AI Act conformity assessment, reproducibility standards, experiment auditability. |

---

## 4. Operations, Deployment & Quality (ISO 15289 & 25010)

| Topic | Document | Description |
|:---|:---|:---|
| **Procedure** | [User Manual](user_manual) | Step-by-step guides for environment setup, data generation, CLI, and REST endpoints. |
| **DeploymentView** | [Production Operations](production_operations) | Docker containerization, Docker Compose multi-service setup, runbook & troubleshooting. |
| **Report** | [Experiment Logs](experiment_logs) | MLflow tracking schema, parameters, metrics, and artifact layout. |
| **QualityView** | [Test Plan & Report](test_plan_report) | ISO 25010 software quality evaluation, 29 Pytest suites, performance benchmarks. |

---

## 5. 1:1 Structural Codebase Mirror (Modules)

| Subsystem | Source Path | Wiki Specification Page | Key Symbols |
| :--- | :--- | :--- | :--- |
| **Root** | `src/regression_model_template/__init__.py` | [`__init__.py`](pkg_init) | Package metadata |
| **Root** | `src/regression_model_template/__main__.py` | [`__main__.py`](pkg_main) | CLI dispatcher |
| **Root** | `src/regression_model_template/init_data.py` | [`init_data.py`](init_data) | `generate_data` |
| **Root** | `src/regression_model_template/scripts.py` | [`scripts.py`](scripts) | `main` |
| **Root** | `src/regression_model_template/settings.py` | [`settings.py`](settings) | `Settings`, `MainSettings` |
| **controller** | `src/regression_model_template/controller/__init__.py` | [`controller/__init__.py`](controller_init) | Controller exports |
| **controller** | `src/regression_model_template/controller/kafka_app.py` | [`kafka_app.py`](controller_kafka_app) | `RateLimiter`, `PredictionRequest`, `FastAPIKafkaService` |
| **core** | `src/regression_model_template/core/__init__.py` | [`core/__init__.py`](core_init) | Core domain exports |
| **core** | `src/regression_model_template/core/metrics.py` | [`metrics.py`](core_metrics) | `Metric`, `SklearnMetric`, `Threshold` |
| **core** | `src/regression_model_template/core/models.py` | [`models.py`](core_models) | `Model`, `BaselineSklearnModel` |
| **core** | `src/regression_model_template/core/schemas.py` | [`schemas.py`](core_schemas) | `InputsSchema`, `TargetsSchema`, `OutputsSchema` |
| **io** | `src/regression_model_template/io/__init__.py` | [`io/__init__.py`](io_init) | I/O layer exports |
| **io** | `src/regression_model_template/io/configs.py` | [`configs.py`](io_configs) | `parse_file`, `merge_configs` |
| **io** | `src/regression_model_template/io/datasets.py` | [`datasets.py`](io_datasets) | `Reader`, `ParquetReader`, `Writer`, `ParquetWriter` |
| **io** | `src/regression_model_template/io/osvariables.py` | [`osvariables.py`](io_osvariables) | `Singleton`, `Env` |
| **io** | `src/regression_model_template/io/registries.py` | [`registries.py`](io_registries) | `Loader`, `Register`, `MlflowRegister` |
| **io** | `src/regression_model_template/io/services.py` | [`services.py`](io_services) | `Service`, `LoggerService`, `MlflowService` |
| **jobs** | `src/regression_model_template/jobs/__init__.py` | [`jobs/__init__.py`](jobs_init) | Jobs layer exports |
| **jobs** | `src/regression_model_template/jobs/base.py` | [`base.py`](jobs_base) | `Job` (Context manager base) |
| **jobs** | `src/regression_model_template/jobs/evaluations.py` | [`evaluations.py`](jobs_evaluations) | `EvaluationsJob` |
| **jobs** | `src/regression_model_template/jobs/explanations.py` | [`explanations.py`](jobs_explanations) | `ExplanationsJob` (SHAP) |
| **jobs** | `src/regression_model_template/jobs/inference.py` | [`inference.py`](jobs_inference) | `InferenceJob` |
| **jobs** | `src/regression_model_template/jobs/promotion.py` | [`promotion.py`](jobs_promotion) | `PromotionJob` |
| **jobs** | `src/regression_model_template/jobs/training.py` | [`training.py`](jobs_training) | `TrainingJob` |
| **jobs** | `src/regression_model_template/jobs/tuning.py` | [`tuning.py`](jobs_tuning) | `TuningJob` |
| **utils** | `src/regression_model_template/utils/__init__.py` | [`utils/__init__.py`](utils_init) | Utilities exports |
| **utils** | `src/regression_model_template/utils/searchers.py` | [`searchers.py`](utils_searchers) | `Searcher`, `GridCVSearcher` |
| **utils** | `src/regression_model_template/utils/signers.py` | [`signers.py`](utils_signers) | `Signer`, `InferSigner` |
| **utils** | `src/regression_model_template/utils/splitters.py` | [`splitters.py`](utils_splitters) | `Splitter`, `TrainTestSplitter`, `TimeSeriesSplitter` |
