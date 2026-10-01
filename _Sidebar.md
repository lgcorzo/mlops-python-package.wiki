## 🏠 Navigation

- [Home](Home)
- [Master Index](index)
- [Glossary](GLOSSARY)
- [Documentation Guide](README)

## 📊 Architecture (ISO 42010)

- [Business Context](business_context)
- [Strategic Design](strategic_design)
- [Tactical Design](tactical_design)
- [Lifecycle Job Specs](agent_specifications)
- [Runtime Sequences](runtime_sequences)
- [Data Model & Contracts](mission_data_model)
- [Infrastructure Adapters](infrastructure_adapters)

## 🔒 Security & Governance

- [Security Architecture](security_architecture)
- [HITL Governance](hitl_governance)
- [Verification Triad](verification_triad)
- [Compliance & Audit](compliance_audit)

## 📖 Operations & Quality

- [User Manual](user_manual)
- [Production Operations](production_operations)
- [Experiment Logs](experiment_logs)
- [Test Plan & Report](test_plan_report)

## 📦 Source Modules (1:1 Mirror)

### Package Root
- [`__init__.py`](pkg_init)
- [`__main__.py`](pkg_main)
- [`init_data.py`](init_data)
- [`scripts.py`](scripts)
- [`settings.py`](settings)

### controller
- [`controller/__init__.py`](controller_init)
- [`kafka_app.py`](controller_kafka_app)

### core (Domain)
- [`core/__init__.py`](core_init)
- [`metrics.py`](core_metrics)
- [`models.py`](core_models)
- [`schemas.py`](core_schemas)

### io (Infrastructure & I/O)
- [`io/__init__.py`](io_init)
- [`configs.py`](io_configs)
- [`datasets.py`](io_datasets)
- [`osvariables.py`](io_osvariables)
- [`registries.py`](io_registries)
- [`services.py`](io_services)

### jobs (Lifecycle Stages)
- [`jobs/__init__.py`](jobs_init)
- [`base.py`](jobs_base)
- [`evaluations.py`](jobs_evaluations)
- [`explanations.py`](jobs_explanations)
- [`inference.py`](jobs_inference)
- [`promotion.py`](jobs_promotion)
- [`training.py`](jobs_training)
- [`tuning.py`](jobs_tuning)

### utils (Utilities)
- [`utils/__init__.py`](utils_init)
- [`searchers.py`](utils_searchers)
- [`signers.py`](utils_signers)
- [`splitters.py`](utils_splitters)
