# 🧠 Intelligent Contextual Legal Verification System (ICLVS)
### Interactive Demonstrative Prototype — AI-Driven Legal Compliance Framework

The **Intelligent Contextual Legal Verification System (ICLVS)** is a legal-tech framework designed to automate legal clause verification, adaptation, and traceability across jurisdictions through artificial intelligence.

This repository contains:
- A **demonstrative web prototype** (`pilot.html`) that shows clause verification and audit trace generation.  
- A **Python core logic** (`iclvs_core.py`) for normative reasoning and compliance scoring.  
- A **normative dataset** (`normative_rules.json`) defining jurisdictional parameters.  
- A **traceability model** producing SHA-256 hash-based logs for evidentiary purposes.

> ⚖️ Developed as a demonstrative framework for *AI-Driven Regulatory Compliance and Legal Transparency*, suitable as functional evidence under the **EB-2 NIW (National Interest Waiver)** category.

---

## 1️⃣ Project Overview

The *ICLVS* project bridges legal verification and computational logic through contextual AI reasoning and traceable outcomes.

### Objectives
- Automate detection of jurisdictional inconsistencies.  
- Enhance normative alignment and clause adaptation accuracy.  
- Provide explainable, auditable outputs for regulatory and evidentiary use.

### Methodology
1. **Ingest:** Parse and classify legal text.  
2. **Reasoning:** Apply jurisdictional AI rules for compliance.  
3. **Adaptation:** Rewrite clauses according to normative models.  
4. **Traceability:** Create hash-based logs for verifiable transparency.

> ICLVS connects legal analysis with algorithmic governance and responsible AI.

---

## 2️⃣ System Architecture

The architecture follows a four-layer design:

| Layer | Function | Description |
|--------|-----------|-------------|
| **Ingest Layer** | Document Intake | Extracts text and metadata. |
| **Reasoning Layer** | Contextual AI Engine | Analyzes and scores legal clauses. |
| **Adaptation Layer** | Normative Alignment | Suggests compliant rewrites. |
| **Traceability Layer** | Evidentiary Log | Generates SHA-256 hashes and trace IDs. |

![System Architecture](https://tuusuario.github.io/ICLVS-LegalTech/assets/architecture.svg)

---

## 3️⃣ Demonstrative Prototype

The **interactive pilot** (`pilot.html`) visually replicates the ICLVS process.

### Core Features
- Clause analysis and compliance scoring (0–100).  
- Jurisdictional matching (Florida, New York, California).  
- Automatic SHA-256 hash generation.  
- JSON export for evidence and documentation.

> The prototype is fully client-side and serves as a verifiable proof-of-concept for academic and legal-tech purposes.

---

## 4️⃣ Normative Dataset

The `normative_rules.json` file defines the rule structures for each jurisdiction.

### Dataset Structure
- **jurisdictions:** list of regional rule sets.  
- **clause_types:** categories such as governing law, venue, termination.  
- **weights:** scoring coefficients for must/avoid terms.  
- **templates:** text suggestions for legal adaptation.

### Example
```json
{
  "name": "Florida",
  "clause_types": {
    "governing_law": {
      "must_keywords": ["Florida", "FL Statutes"],
      "template": "This Agreement shall be governed by the laws of the State of Florida."
    }
  }
}