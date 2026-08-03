# Mermaid Knowledge Base — Master Index
> Generated: 2026-05-31 | Alcon DH Connect Integration Platform

## Artifacts

| File | Description | Use For |
|---|---|---|
| [00_phase1_inventory.md](00_phase1_inventory.md) | Full diagram inventory: 48 projects, ~120 diagrams, grouped by domain | Audit, navigation, finding a specific diagram by ID |
| [01_knowledge_base.md](01_knowledge_base.md) | Complete KB: system architecture, process catalog, system catalog, integration catalog, data dictionary, business rules, decision log, gap analysis, glossary | Product management, BA, solution architecture, developer onboarding |
| [02_ai_context.md](02_ai_context.md) | Compact AI-optimized context file | Paste into Claude/ChatGPT/Cursor/Copilot as project context |
| [mermaid-kb-prompt.md](../mermaid-kb-prompt.md) | The generator prompt used to produce this KB | Re-run or extend this KB |

## Quick Facts

- **Platform:** Alcon DH Connect (EHR → Rhapsody → HDS / Smart Solutions / Clinic Connect)
- **EHRs:** ModMed, Nextech, NextGen
- **Integration Engine:** Rhapsody (containerized, NTT IoT edge-deployed)
- **Standards:** FHIR R4/STU3, DICOM, OAuth 2.0, JWT
- **Scale:** 16 customers / 17 facilities (3P device pipeline, Apr 2026)

## Top Diagrams to Read First

1. `System Architecture` (81a3d07d) — master data flow
2. `Customer Workflow` (a5a84675) — clinical end-to-end
3. `E2E Authentication Decision & Routing` (22663015) — auth toolkit
4. `Workstream B - Rhapsody - UC 3.1` (af4645ab) — surgery creation (most complex flow)
5. `Rhapsody Edge Provisioning Diagram` (a29d0905) — edge lifecycle
6. `3P Pipeline Architecture` (53c6469d) — device ingestion + performance findings

## Critical Action Items (from Gap Analysis)

1. 🔴 **Fix file descriptor limit** on 3P device pipeline: raise `ulimit -n` from 1,024 to 65,536
2. 🟡 **Complete NextGen PDF Upload** (R9 is placeholder)
3. 🟡 **Finalize HDS API contract** for allergy/medication endpoints (INT-006)
4. 🟡 **Fix Customer Offboarding - High Level diagram** (node labels are placeholders s1–s27)
5. 🟡 **Document post-op flow** for Nextech and NextGen
6. 🟢 **Clean up 13 empty projects** in Mermaid workspace
