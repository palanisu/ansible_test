# VC Delta Comparison Automation

This repository implements a **robust normalization and delta comparison pipeline**
for VM metadata collected from **multiple VC environments with different data schemas**.

The solution ensures:
- clean separation of concerns
- identical normalized outputs
- reliable delta comparison

---

## 🎯 Problem Statement

- VC1 and VC2 expose VM data in **different JSON formats**
- Key fields (`name`, `uuid`) use **different attribute names**
- Some attributes are scalar, others are multi-valued
- Direct comparison is unreliable

**Goal:**  
Produce a **normalized output** from each VC and perform a **stable delta comparison**.

---

## 🧠 Design Principles

- **Normalize early, compare late**
- VC-specific logic belongs only in filter scripts
- Delta logic must be **VC-agnostic**
- Output schema must be **identical**
- Identity fields are fixed (`name`, `uuid`)
- Dynamic tags come from Ansible defaults + extra vars

---

## 🏗️ High-Level Architecture

```mermaid
flowchart TD
    A[VC1 Raw Results] --> B[VC1 Filter Script]
    C[VC2 Raw Results] --> D[VC2 Filter Script]

    B --> E[Normalized VC1 JSON]
    D --> F[Normalized VC2 JSON]

    E --> G[Delta Comparison Script]
    F --> G

    G --> H[CSV / Excel Report]
