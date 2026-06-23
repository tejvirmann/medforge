# medforge

> Transform raw institutional health and trial data into clean, AI-ready datasets — locally, with privacy built in.

---

## The Problem

Hospitals, clinical research organizations, and pharma teams are sitting on enormously valuable data. The problem isn't access — it's that the data is:

- Full of PHI/PII that can't leave the institution
- Inconsistently formatted across systems (EHR exports, HL7/FHIR, trial CSVs)
- Structurally hostile to AI pipelines — bad field names, mixed types, implicit nulls

The result: data that exists but can't be used.

---

## What medforge does

medforge is a local pipeline with three stages:

### 1. De-identification
Strips or generalizes PHI/PII to HIPAA Safe Harbor standards (18 identifier types). Optional Expert Determination mode for high-sensitivity datasets like rare disease cohorts or small trials.

### 2. Synthetic Data Generation
For datasets too sparse or re-identifiable even after de-identification, medforge generates statistically faithful synthetic records that preserve the distributional properties of the source data without containing any real patient information.

### 3. Schema Normalization
Converts messy source data into clean, consistently structured, AI-ready output — typed columns, normalized field names, explicit nulls, embedded metadata. The output slots directly into AI context windows, RAG pipelines, and AI harnesses without additional preprocessing.

---

## Pipeline Overview

```
Raw EHR / Trial Data
        ↓
  De-identification
        ↓
  Synthetic Fill (optional)
        ↓
  Schema Normalization
        ↓
  AI-Ready Dataset Output
```

Everything runs **locally**. No data leaves your infrastructure.

---

## Use Cases

- Hospital systems preparing EHR data for internal AI tooling
- CROs and sponsors normalizing clinical trial data across sites
- Research institutions enabling governed data sharing without raw exposure
- Any institution that needs to move from "we have data" to "we can use it"

---

## Status

🚧 Early development. Contributions and feedback welcome.

---

## Contributing

PRs and issues welcome. If you're working in health data, clinical trials, or AI infrastructure and want to shape the roadmap, open an issue and introduce yourself.

---

## License

MIT
