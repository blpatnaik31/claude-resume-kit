# AI Context File — Alcon DH Connect Integration Platform
> Optimized for: Claude, ChatGPT, Gemini, Cursor, Windsurf, GitHub Copilot
> Generated: 2026-05-31 | Source: ~120 Mermaid diagrams across 35 active projects

---

## What This System Is

**DH Connect** is Alcon's EHR integration platform for ophthalmic surgical workflows. It synchronizes patient demographics, surgical schedules, and clinical outcomes between three EHR systems and Alcon's clinical applications. The integration engine is **Rhapsody**, deployed as Docker containers on NTT-managed edge devices.

**One-line summary:** Clinic enters data in EHR → Rhapsody transforms and routes it → Alcon's platforms receive it → surgical plans flow back to devices and EHR.

---

## Core Systems

| System | Role | Key APIs / Protocols |
|---|---|---|
| **Rhapsody** | Integration middleware / message broker | Internal routing; exposes HTTP endpoints |
| **HDS** | Alcon's central patient data store | `POST /api/v1/patient/create*` |
| **Smart Solutions (SS)** | Surgical intelligence platform | REST; sends PDFs back to EHR |
| **Clinic Connect (CC)** | Practice management portal | `POST/GET/PATCH /Patient`, `POST/PATCH /Surgery` |
| **Adi Planner** | Surgical planning app | Receives FHIR data; exports to Alcon devices |
| **ModMed EHR** | Source EHR (FHIR R4) | OAuth 2.0 |
| **Nextech EHR** | Source EHR | OAuth + JWT |
| **NextGen EHR** | Source EHR (custom JSON) | OAuth 2.0, per-practice tokens |
| **AWS Secrets Manager** | Credential store | Java SDK `FetchAWSCreds.fetchSecrets()` |
| **NTT IoT Platform** | Edge device lifecycle | Docker compose desired-state |

---

## Rhapsody Component Model (SSD Framework)

Every Rhapsody route uses these numbered layers:
- **SSD-1** Communication Points (protocol termination: FHIR, HL7, REST, SFTP, DICOM)
- **SSD-2** Routing Engine (message routing and rules)
- **SSD-3** Transformation & Mapping (format conversion, field mapping)
- **SSD-4** Message Store (implicit audit log — always active, never shown)
- **SSD-5** Monitoring & Alerting
- **SSD-7** Security & Access Control (OAuth, JWT, TLS, RBAC)
- **SSD-8** Error Handling & Retry (DLQ, backoff)
- **SSD-9** Config & Version Control

---

## Key Integration Patterns

### Standard EHR Sync Route Pattern
```
Timer/Manual Trigger
  → Set org context (lookup AlconSS_Practice_Details)
  → [+90s delay if manual]
  → HTTP GET from EHR
     → 401 → OAuth/JWT token refresh → retry
     → 500 → Error Handler → retry (limit 3) → DLQ
     → 200/201 → Transform/Map
  → HTTP POST to SS or HDS
     → 401 → JWT OAuth refresh → retry
     → 409/422 → Sink (conflict logged)
     → 200/201 → Sink (success)
```

### Auth Toolkit Decision Tree
```
Has token in transientState AND not 401?
  YES → reuse token, route to callback
  NO (pVaultInterface=jwt) → JWT OAuth flow
     → Sign JWT (aud/iss/sub/exp) with private key
     → POST to IAM URL via MuleSoft proxy
     → 200 → parse access_token + expiry → store in transientState.{SourceID}_Token
     → non-200 → retry up to Alcon_IAM_Max_Retry_Limit → addError
  NO (pVaultInterface=oauth) → OAuth client credentials flow
```

### Retry Policy (Standard)
- Number of Retries: 5
- Retries before Notification: 5
- Retry Delay: 5,000ms
- Idle Timeout: 0ms (disabled)
- Connect/Read Timeout: 60,000ms

---

## Data Flows

### Patient Sync (All EHRs → HDS + SS)
```
EHR (Patient + Appointment)
  → Rhapsody: R1/R3/R7 (EHR → HDS mapper)
  → HDS: POST Patient + Appointment
  → Rhapsody: R2/R4/R8 (EHR → SS demographics)
  → Smart Solutions: POST Patient demographics
```

### Surgery Sync (EHR → Clinic Connect)
```
EHR Appointment update (type=Surgery, surgeon in allowed list)
  → Rhapsody: debatch, filter, map surgeon+ASC+type+eye
  → Check if Patient exists in CC
     → Patient found → POST /Surgery to CC
     → Patient not found → POST /Patient (with field locks) → POST /Surgery
```

### PDF Upload (SS → EHR)
```
Smart Solutions generates PDF report
  → Rhapsody: R5/R6 (SS → EHR PDF)
  → Fetch PDF from HDS S3 bucket
  → Map to EHR DocumentReference
  → Upload to ModMed/Nextech document store
  → NextGen: PLACEHOLDER (not implemented)
```

### Post-Op Loop
```
Clinic User enters VA + Refraction in EHR
  → EHR publishes FHIR Observation
  → Rhapsody upserts in Adi Planner
  → Adi Planner runs outcome analysis
```

---

## Key Business Rules

1. `AppointmentType` must equal "Surgery" to trigger surgery creation in CC
2. Surgeon must be in allowed list; ASC mapped from EHR via lookup table
3. EHR-sourced patient fields are **locked read-only** in CC/AP UI
4. Policy violations (wrong surgeon/type/reason) return FHIR 422; no CC write
5. All CC create/update calls carry `correlationId` for idempotency
6. Manual sync adds **90-second delay** before downstream routing
7. `configName.txt` change on edge → atomic rewrite of `rhapsody.env` → restart ONLY Rhapsody
8. Token cached in `transientState`; fetched fresh only on miss or 401
9. AWS Secrets Manager credentials cached in transient memory; Java fetch on cache miss
10. On retry exhaustion → DLQ → alert operations team

---

## Critical Known Issues (as of Apr 2026)

| Issue | Severity | Detail |
|---|---|---|
| File descriptor limit | **CRITICAL** | `ulimit -n = 1,024` on 3P device pipeline; caused 40 connection aborts in load test. Fix: raise to 65,536 |
| JVM heap | Medium | 65.1% peak at 12 GiB max; 17 GiB RAM available → increase to 20 GiB |
| NextGen PDF Upload | Low | R9 route is placeholder; not implemented |
| Customer Offboarding diagram | Low | Node labels use placeholder IDs (s1–s27); content not readable |

---

## Lookup Tables & Config Keys

| Key | Purpose |
|---|---|
| `AlconSS_Practice_Details` | Maps `orgId` → org name, workflow, EMR type, environment |
| `transientState.{SourceID}_Token` | Cached OAuth/JWT access token per source |
| `transientState.AccessToken_Nextgen_{practiceID}` | NextGen per-practice token |
| `Alcon_IAM_Max_Retry_Limit` | Max JWT/OAuth retry attempts |
| `pVaultInterface` | Auth type selector: `jwt` or `oauth` |
| `pSourceID` | Token cache key identifier |
| `pCallbackRoute` | Dynamic router destination after auth |
| `pOrganizationName`, `pWorkflow`, `pEnv`, `pEMR` | Practice routing context |
| `pTriggerEvent` | `manual` or `timer` |
| `pBackfill` | `0` (live) or `1` (backfill) |

---

## File / Path References

| Path | Purpose |
|---|---|
| `/mnt/ebs/rhapsody/` | Root persistent storage on edge host |
| `/mnt/ebs/rhapsody/customer-config/configName.txt` | Current config name for this device |
| `/mnt/ebs/rhapsody/customer-config/env/rhapsody.env` | Atomic-written env vars (engineName, configName, license, S3 vars) |
| `/mnt/ebs/rhapsody/state/data/` | Runtime Rhapsody state |
| `/mnt/ebs/rhapsody/state/backups/` | Rhapsody backups |
| `GET /share/api/manualsync?orgId={id}` | Manual sync trigger endpoint (port 5200) |
| `POST /patientMeasurements` | 3P device measurement ingest (port 443) |

---

## Stakeholders (Inferred)

| Role | Responsibilities |
|---|---|
| Digital Architect | Edge device provisioning; NTT platform management |
| Integration Engineer | Rhapsody route development; customer offboarding |
| Edge Ops / SRE | Edge device decommission; infrastructure |
| Security / Compliance | Credential management; retention rules |
| Customer Success | Offboarding intake; stakeholder communication |
| Clinic User | Patient intake; counseling; post-op documentation |
| Surgeon | Plan approval; surgery execution |
| Care Coordinator | Scheduling; OR prep; EHR sync |
| OR Team | Load surgical plans on Alcon devices |
| Operations (Ops) | DLQ alerts; retry monitoring |

---

## Source Diagram Quick Reference

| Diagram Title | Document ID | Project | What It Shows |
|---|---|---|---|
| System Architecture | 81a3d07d | Personal | Master data flow across all EHRs |
| Rhapsody Edge Provisioning Lifecycle | 02db0fde | Personal | Edge container lifecycle (concise) |
| Rhapsody Edge Provisioning Diagram | a29d0905 | Personal | Edge container lifecycle (detailed) |
| E2E Authentication Decision & Routing | 22663015 | Alcon Auth Toolkit | Full auth decision tree |
| JWT OAuth Grant Flow | 1ce69bc1 | Alcon Auth Toolkit | JWT flow sequence |
| Token Reuse & 401 Recovery | 6ff7be06 | Alcon Auth Toolkit | Token caching / 401 recovery |
| E2E AWS Secret Manager | 04ca5180 | Alcon Secret Manager | Credential fetch/cache/refresh |
| Patient Journey | 76441b8b | EHR Integration | Clinical journey (Adi ecosystem) |
| Customer Journey | 04be0b05 | EHR Integration | Same with actor effort ratings |
| Customer Workflow | a5a84675 | EHR Integration | System-level workflow diagram |
| Patient Intake & Sync | ea4410d8 | Personal | Patient sync sequence |
| Workstream B - Rhapsody - UC 3.1 | af4645ab | Personal | Surgery creation (3 scenarios) |
| Workstream B - Rhapsody - UC3.2 | 1fb94cf8 | Personal | Surgery creation (2 more scenarios) |
| Workstream B - Rhapsody - UC 4 | bbc5290b | Personal | Surgery update / cancel |
| Plan Approval & Export | 04ba2b91 | Personal | Surgeon plan approval |
| Surgery Execution | 7d1e6436 | Personal | OR execution flow |
| Post-Op Updates | e661dcfd | Personal | Post-op data loop |
| Rhapsody Seq Dgm - Fetch Access Token | 92c33a93 | Personal | NextGen token timer |
| Manual Sync Workflow | 006fba3d | ModMed Manual Sync | Manual sync entry point |
| Manual Sync — E2E Workflow | 359e3b9d | NextGen Manual Sync | Detailed manual sync flow |
| Backfill Patient - Workflow | 352099dc | Backfill (Oct) | Patient backfill flow |
| Backfill Surgery - Workflow | 65e5e156 | Backfill (Oct) | Surgery backfill flow |
| Practices Surgery – E2E Workflow | c713116a | Surgery (Nextech) | Full surgery sync with OAuth/retry |
| Sequence - ModMed Surgery (Happy Path) | 170f9316 | Surgery (ModMed) | ModMed surgery happy path |
| Modmed PDF Upload Rhapsody Design | 54041170 | PDF | PDF upload Rhapsody internal design |
| Customer Offboarding - IE | ad2c8664 | Process Diagrams | IE offboarding sequence |
| 3P Pipeline Architecture | 53c6469d | 3P Devices | 3P device ingestion pipeline |
| Bottleneck Priority Stack | 2d8bd871 | 3P Devices | Performance bottleneck analysis |
| Load test design | 90d808c9 | 3P Devices | Load test routing design |
| Data Tx Mapping: ModMed to DH Connect | 9df99d9d | Patient Data Fetch | ModMed field mapping |
| Backup and Restore Process | 5bf59e72 | Backup & Restore | Multi-AZ AWS HA design |
| Route_HAPI_PatientData_toHDS | 6153733d | HAPI FHIR | HAPI FHIR → HDS route |
| Conceptual Flow (Patient Chart Fields) | 12feed0a | Patient Chart Field Mapping | Allergy + medication sync design |
| E2E Workflow (GET Request Foundation) | c628bafd | Alcon SS GET Foundation | Full platform edge + EHR GET flow |
