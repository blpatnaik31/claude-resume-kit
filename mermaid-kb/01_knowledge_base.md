# Alcon DH Connect — Enterprise Knowledge Base
> Generated: 2026-05-31 | Source: Mermaid Chart workspace (~120 diagrams, 35 active projects)
> Traceability: Every section links back to source diagram IDs and project IDs.

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Business Domains](#business-domains)
4. [Process Catalog](#process-catalog)
5. [System Catalog](#system-catalog)
6. [Integration Catalog](#integration-catalog)
7. [Data Dictionary](#data-dictionary)
8. [Business Rules Repository](#business-rules-repository)
9. [Decision Log](#decision-log)
10. [Cross-Diagram Relationship Map](#cross-diagram-relationship-map)
11. [Gap Analysis](#gap-analysis)
12. [Glossary](#glossary)

---

## Executive Summary

The **DH Connect (formerly Alcon Smart Solutions / Clinic Connect)** platform is a healthcare integration system that synchronizes patient, appointment, and surgical data between multiple EHR systems and Alcon's proprietary clinical platforms. The integration engine is **Rhapsody**, deployed on NTT IoT-managed edge devices.

### Core Value Proposition
- Clinicians enter data once in their EHR; it flows automatically to Alcon's Adi Planner, Clinic Connect, and Smart Solutions
- Surgical plans flow from Adi Planner back to Alcon devices (IOL Master 700, ARGOS, CATALYS, etc.) without manual re-entry
- Post-op outcomes feed back into the EHR closing the clinical documentation loop

### Platform Scope
| Dimension | Detail |
|---|---|
| EHR Systems Integrated | ModMed, Nextech, NextGen (Epic referenced in architecture) |
| Downstream Platforms | HDS (Healthcare Data Store), Smart Solutions (SS), Adi Planner, Clinic Connect |
| Integration Engine | Rhapsody (containerized, edge-deployed via NTT IoT) |
| Standards | FHIR R4, FHIR STU3, DICOM, HL7, OAuth 2.0 / JWT |
| Deployment Model | Edge containers (NTT-managed) + Cloud (AWS, multi-AZ) |
| Current Scale | 16 customers / 17 facilities (3P device pipeline as of Apr 2026) |

### Key Workstreams
| Workstream | Description |
|---|---|
| **Patient Sync** | Demographic + appointment data from EHR → HDS + Smart Solutions |
| **Surgery Sync** | Surgical schedule, surgeon, ASC, IOL plan → Clinic Connect |
| **PDF Upload** | Surgical plan PDFs from SS/HDS → EHR document stores |
| **Backfill** | Historical patient/surgery data load for new practice onboarding |
| **Manual Sync** | On-demand trigger for any of the above (HTTP GET endpoint) |
| **Post-Op** | VA + refraction outcomes from EHR → Adi Planner |
| **Patient Chart Fields** | Allergy + medication data from EHR → HDS (new capability) |

---

## System Architecture

**Source diagram:** `System Architecture` (81a3d07d) — Project: Personal (737c8044)

### High-Level Data Flow

```
EHR Systems                 Rhapsody (Integration Engine)           Platforms
──────────                  ──────────────────────────────          ─────────
ModMed                      R1: ModMed → HDS Patient+Appt ──────→  HDS
  Patient ──────────────→   R2: ModMed → SS Demographics ────────→  Smart Solutions
  Appointment ──────────→   R5: SS → ModMed PDF Upload ←──────────  Smart Solutions

Nextech                     R3: Nextech → HDS Patient+Appt ─────→  HDS
  Patient ──────────────→   R4: Nextech → SS Demographics ────────→ Smart Solutions
  Appointment ──────────→   R6: SS → Nextech PDF Upload ←──────────  Smart Solutions

NextGen                     R7: NextGen → HDS Patient+Appt ────→   HDS
  Patient ──────────────→   R8: NextGen → SS Demographics ─────→   Smart Solutions
  Appointment ──────────→   R9: SS → NextGen PDF Upload ←──────────  Smart Solutions (placeholder)
```

### Rhapsody Component Model (SSD Framework)

Each Rhapsody route follows a standard component model:

| Component | Role |
|---|---|
| **SSD-1** Communication Points | Protocol termination: HL7, FHIR REST, SFTP, DICOM. Receive/send messages |
| **SSD-2** Routing Engine | Direct messages between CPs; enforce routing rules |
| **SSD-3** Transformation & Mapping | Format conversion, schema normalization, identifier mapping |
| **SSD-4** Message Store | Implicit audit log of all transactions (always active, not shown in diagrams) |
| **SSD-5** Monitoring & Alerting | Real-time monitoring, alerting, dashboards |
| **SSD-6** Management Console | UI for configuration, monitoring, user management |
| **SSD-7** Security & Access Control | Authentication, authorization, TLS, RBAC |
| **SSD-8** Error Handling & Retry | Retries, DLQ, fault tolerance |
| **SSD-9** Config & Version Control | Versioned configs, CI/CD, environment overrides |

### Infrastructure (Backup & Restore)
**Source:** `Backup and Restore Process` (5bf59e72)

- **Multi-AZ AWS deployment**: Primary EC2 + 2 Backup EC2 instances across us-east-1a/b/c
- **EBS Volumes**: Root + Data volumes replicated via snapshot
- **Network Load Balancer** distributes across all three AZs
- Rhapsody persistent state stored on `/mnt/ebs/rhapsody/` (host-mounted, survives container restarts)

---

## Business Domains

### Domain 1: Clinical Workflow (Alcon Adi Platform)
**Source diagrams:** Patient Journey (76441b8b), Customer Journey (04be0b05), Customer Workflow (a5a84675)

The end-to-end ophthalmic surgical workflow spans five stages:

| Stage | Location | Key Systems | Actors |
|---|---|---|---|
| 1. Patient Intake | Clinic | EHR, DICOM Server → Adi Planner | Clinic User, Care Coordinator |
| 2. Measurement & IOL Calculation | Clinic | ARGOS, IOL Master 700/PentaCAM → Adi Planner | Clinician |
| 3. Counseling & Scheduling | Clinic | Adi Planner → EHR | Clinician, Care Coordinator |
| 4. Plan Approval & OR Prep | Surgery Center | Adi Planner → Alcon Devices, Clinic Connect | Surgeon, Care Coordinator |
| 5. Post-Op Analysis | Clinic | EHR → Rhapsody → Adi Planner | Clinician |

**Business rule:** If `AppointmentType` is outside selection criteria, do NOT create Patient in Clinic Connect or Adi Planner.

### Domain 2: EHR Integration (ModMed)
Projects: Manual Sync (03b38645), Surgery (c118dea3, 56f0ef89), PDF (b627e7bb), Backfill (f3822a65)

- Bidirectional: patient/surgery data out to SS/HDS; PDF documents back in
- Uses OAuth 2.0 client credentials for authentication
- Manual sync endpoint: `HTTPS GET /share/api/manualsync?orgId={OrganizationId}` on port 5200

### Domain 3: EHR Integration (Nextech)
Projects: Manual Sync (cba18f9f), Patient (461ce6e2), Surgery (bd0dcbad), Backfill (27f564d1)

- Same pattern as ModMed but Nextech-specific API adapters
- Surgery flow includes OAuth/JWT token refresh on 401

### Domain 4: EHR Integration (NextGen)
Projects: Patient (56a18626), Manual Trigger (bf285b91), Surgery (fe445722), Manual Sync (5cc98790), Backfill (e0a7a63f)

- Token refresh loop: every 5000ms, per practice ID
- Token stored in `transientState` as `AccessToken_Nextgen_{practiceID}`
- Manual trigger adds 90-second delay before downstream routing

### Domain 5: Infrastructure & Platform
Projects: Authentication Toolkit (8ed60463), Secret Manager (0854b593), Backup/Restore (eff5851e), Rhapsody Edge (Personal/737c8044)

- Centralized auth toolkit used by all EHR routes
- AWS Secrets Manager for credential storage
- Edge device lifecycle managed via NTT IoT Platform

### Domain 6: Performance & 3P Devices
Project: 3P Devices (a449519e)

- 16 customers / 17 facilities sending device measurements
- 4,282 total messages received in load test
- **Critical bottleneck identified:** file descriptor limit (`ulimit -n = 1,024`) caused 40 connection aborts
- Pipeline: Device → HTTP Server → transportRoute (82.2% processing time) → eventPubRoute (17.8%)

---

## Process Catalog

### P-001: Patient Intake & Sync
**Source:** `Patient Intake & Sync` (ea4410d8)
- **Purpose:** Synchronize new/updated patient demographics from EHR into Clinic Connect and Adi Planner
- **Trigger:** Clinic User enters patient + appointment in Clinic Connect
- **Actors:** Clinic User, Rhapsody, EHR (FHIR), Adi Planner
- **Steps:**
  1. Clinic User enters Patient + Appointment in CC
  2. CC sends FHIR Patient/Appointment to Rhapsody (Bearer Token)
  3. Rhapsody queries EHR: `FHIR Patient.search` (criteria: MRN + DOB + First + Last + Gender)
  4. EHR returns: 200 OK (match) / 404 (not found) / 409 (duplicates)
  5. Rhapsody returns result to CC (create/update or error)
  6. CC creates/updates Patient in Adi Planner (EHR-sourced fields are read-only)
- **Business Rule:** EHR-sourced fields locked read-only in CC/AP UI
- **Related Diagrams:** ea4410d8, af4645ab

---

### P-002: Surgery Creation (UC 3.1 — Appointment Meets Criteria)
**Source:** `Workstream B - Rhapsody - UC 3.1` (af4645ab)
- **Purpose:** Create surgery record in Clinic Connect when appointment type/surgeon/reason meets selection criteria
- **Trigger:** EHR appointment update (scheduler poll with `lastUpdated` filter)
- **Scenarios:**
  - **1a:** Patient exists in CC → create surgery only
  - **1b:** Patient not found + surgeon meets criteria → create patient then surgery
  - **1c:** Patient not found + surgery reason updated → create patient then surgery
- **Key Logic:**
  - Debatch appointments; filter on `AppointmentType = Surgery`
  - Validate surgeon against allowed list
  - Map surgeon + ASC using mapping table
  - Derive surgery type + eye from purpose/comment fields
- **Error Handling:** Transient failures → retry with backoff+jitter → DLQ on exhaustion → ops alert
- **Idempotency:** `correlationId` / `idempotencyKey` passed on all create calls

---

### P-003: Surgery Update (UC 4)
**Source:** `Workstream B - Rhapsody - UC 4` (bbc5290b)
- **Purpose:** Update or cancel surgery in Clinic Connect when EHR appointment changes
- **Scenarios:**
  - **1a/1b/1c:** Surgery type/surgeon/purpose outside policy → reject, return FHIR 422
  - **2:** Fields within policy → PATCH surgery
  - **3:** Appointment canceled → PATCH surgery status = Canceled
- **Business Rule:** Policy rejection does not write to Clinic Connect at all

---

### P-004: Plan Approval & Export
**Source:** `Plan Approval & Export` (04ba2b91)
- **Purpose:** Surgeon approves surgical plan; plan exported to Alcon device + EHR + DICOM
- **Actors:** Surgeon, Adi Planner, EHR (FHIR), DICOM Server, Alcon Sx Device
- **Steps:**
  1. Surgeon reviews + approves plan in Adi Planner
  2. AP exports to Alcon device (device-specific format)
  3. AP updates EHR via FHIR Procedure/ServiceRequest
  4. AP stores plan docs (PDF) + key images in DICOM server

---

### P-005: Surgery Execution
**Source:** `Surgery Execution` (7d1e6436)
- **Steps:**
  1. OR Team loads exported plan on Alcon Sx Device
  2. Device sends surgery logs/details back to Adi Planner post-execution
  3. AP writes FHIR Procedure outcome update to EHR

---

### P-006: Post-Op Updates
**Source:** `Post-Op Updates` (e661dcfd)
- **Steps:**
  1. Clinic User enters Post-Op VA + Refraction in EHR
  2. EHR publishes FHIR Observation to Rhapsody
  3. Rhapsody upserts post-op results in Adi Planner
  4. AP runs outcome analysis and refreshes dashboard

---

### P-007: Manual Sync (Generic)
**Source:** `Manual Sync Workflow` (006fba3d), `Manual Sync — E2E Workflow` (359e3b9d)
- **Purpose:** On-demand trigger for any sync workflow (patient, surgery, backfill)
- **Endpoint:** `HTTPS GET /share/api/manualsync?orgId={OrganizationId}` port 5200
- **Security:** TLS 1.2, strong ciphers, no client cert required
- **Steps:**
  1. Caller sends GET request
  2. Rhapsody HTTP Server receives; immediate response: "Message triggered"
  3. Filter extracts `orgId`, looks up `AlconSS_Practice_Details` (org name, workflow, EMR, env)
  4. Sets `pTriggerEvent=manual`, `pBackfill=0`
  5. Dynamic Router routes to org-specific receiver
  6. Practice-specific workflow executes with 90-second delay

---

### P-008: Backfill (Patient)
**Source:** `Backfill Patient - Workflow` (352099dc)
- **Purpose:** Load historical patient records for new practice onboarding
- **Steps:**
  1. Timer/manual trigger sets org + audit context
  2. HTTP GET to EHR for patient bundle
  3. If `pAppointments` missing → fetch appointments from bundle → create custom JSON
  4. On 401 → OAuth token refresh → retry
  5. POST FHIR Patient to Smart Solutions
  6. On 409/422 with `_Patient` in SourceId → route to Endpoint Details + Sink

---

### P-009: Backfill (Surgery)
**Source:** `Backfill Surgery - Workflow` (65e5e156)
- **Steps:**
  1. Timer/manual trigger → optional 90-second delay
  2. HTTP GET surgery details from EMR
  3. On 401 → OAuth refresh → retry
  4. POST surgery to Smart Solutions
  5. On 200/201 → Sink; on 409/422 → Sink; on 500 → Error Handler → retry

---

### P-010: PDF Upload (ModMed)
**Source:** `Modmed PDF Upload Rhapsody Design` (54041170)
- **Purpose:** Upload surgical plan PDFs from HDS/SS to ModMed document store
- **Steps:**
  1. Fetch report bundle from HDS S3 bucket
  2. Validate S3 response; lookup document parameters
  3. Map HDS Report to ModMed DocumentReference
  4. Upload document to ModMed
  5. Validate upload response; on success → Sink; on failure → Error Queue

---

### P-011: Token Acquisition (NextGen)
**Source:** `Rhapsody Seq Dgm - Fetch Access Token` (92c33a93)
- **Purpose:** Maintain fresh OAuth access tokens per practice for NextGen
- **Trigger:** Timer every 5,000ms
- **Steps:**
  1. Look up practice IDs for `value=nextgen`
  2. Create one message per practice; enrich with `practiceID`, `Client_Id`, `Session_id`, `Site_id`, `Grant_type`, `Token_Url`
  3. Get `client_secret` from Vault (`nextgen_{practiceID_no_dashes}`)
  4. POST form-urlencoded to token endpoint (via MuleSoft proxy)
  5. On 200/201: parse + store in `transientState.AccessToken_Nextgen_{practiceID}`
  6. On 403/409/missing token: send to error queue + alert

---

### P-012: Authentication Decision & Routing (Alcon V1)
**Source:** `E2E Authentication Decision & Routing` (22663015), `JWT OAuth Grant Flow` (1ce69bc1), `Token Reuse & 401 Recovery` (6ff7be06)
- **Purpose:** Provide reusable auth toolkit for all Alcon V1 API calls
- **Decision Logic:**
  - Token in `transientState` AND NOT 401 → reuse token, route to callback
  - Missing/invalid token OR 401 AND `pVaultInterface=jwt` → JWT OAuth flow
  - Missing token AND `pVaultInterface=oauth` → OAuth flow
- **JWT Flow:** Sign JWT payload (aud/iss/sub/exp) with private key → POST to IAM URL → parse `access_token` + compute expiry → store in `transientState.{SourceID}_Token`
- **Retry:** Up to `Alcon_IAM_Max_Retry_Limit`; on exhaustion → `addError` and fail route
- **HTTP Client settings:** Retries=-1 (infinite), Retry Delay=5000ms, Idle Timeout=0

---

### P-013: AWS Secret Manager Integration
**Source:** `E2E AWS Secret Manager` (04ca5180)
- **Purpose:** Store and retrieve OAuth credentials from AWS Secrets Manager
- **Operations:**
  - **GET:** Check transient cache → if missing, invoke Java: `FetchAWSCreds.fetchSecrets(SourceIdentifier)` → cache result
  - **PUT:** Write to Sink (HTTP PUT)
- **Timer:** Every 50,000,000ms (payload refresh rate) — updates/clears transient memory keys
- **Retry settings:** 5 retries, 5000ms delay on all communication points

---

### P-014: Rhapsody Edge Provisioning
**Source:** `Rhapsody Edge Provisioning Lifecycle` (02db0fde), `Rhapsody Edge Provisioning Diagram` (a29d0905)
- **Purpose:** Lifecycle management of Rhapsody containers on NTT edge devices
- **Lane 1 — First-Time Provisioning:**
  1. Digital Architect triggers deployment via NTT IoT Platform
  2. NTT applies compose desired-state
  3. Create persistent tree: `/mnt/ebs/rhapsody/*`
  4. Write `configName.txt`, project artifacts, `env/rhapsody.env` (atomic)
  5. Start container; bind-mount persistent dirs
  6. Validate license with Rhapsody Licensing Server
  7. Optionally pull config bundle from S3
- **Lane 2 — Updates/Reboots:**
  1. Read `configName.txt`; if changed → rewrite `rhapsody.env` atomically → restart ONLY Rhapsody service
  2. If unchanged → no-op (idempotent)
- **Key design:** Host paths (`/mnt/ebs`) are authoritative; container FS is ephemeral

---

### P-015: Customer Offboarding
**Source:** `Customer Offboarding - IE` (ad2c8664)
- **Actors:** Customer/Requestor, Customer Success, Integration Engineer, Edge Ops/SRE, Security/Compliance
- **Steps:**
  1. Intake: confirm scope, timing, retention/export needs
  2. Analyze: identify all customer routes/CPs (EHR, DICOM, 3P)
  3. Execute: stop routes, handle in-flight messages, export config, revoke credentials
  4. Edge (Scenario B only): quiesce, shutdown, decommission edge device
  5. Validate: confirm no post-cutover traffic; update docs; close ticket
- **Scenarios:**
  - **A:** EHR Cloud-only offboarding
  - **B:** DICOM/3P + Edge device decommission

---

### P-016: Patient Chart Field Mapping (Allergy + Medication)
**Source:** `Conceptual Flow` (12feed0a)
- **Purpose:** Extend patient record in HDS with allergy and medication data from EHR
- **Steps:**
  1. Trigger: scheduled job or manual sync
  2. Call EHR `GET /Patient/{id}` → demographics
  3. Call EHR `GET /AllergyIntolerance?patient={id}` → allergy list
  4. Call EHR `GET /MedicationStatement?patient={id}` → medication list
  5. Normalize per-EHR payloads; map to FHIR R4 AllergyIntolerance + MedicationStatement/Request
  6. POST to HDS `/api/v1/patient/createallergy` and `/api/v1/patient/createmedication`
  7. HDS resolves patient via EHR primary ID + practice context
- **Note:** Clinical attributes passed through without interpretation

---

## System Catalog

### Rhapsody Integration Engine
- **Description:** Core message broker and integration platform. Containerized on edge devices managed by NTT IoT.
- **Responsibilities:** Protocol translation, routing, transformation, security enforcement, error handling, retry, monitoring
- **Upstream:** ModMed, Nextech, NextGen, Adi Planner, EHR (FHIR), Clinic Connect
- **Downstream:** HDS, Smart Solutions, Alcon Sx Devices, DICOM Server
- **Deployment:** Docker container on NTT-managed edge host; persistent state on `/mnt/ebs/rhapsody/`
- **Config:** `AlconSS_Practice_Details` lookup table (org name, workflow, EMR, env)
- **Source diagrams:** 02db0fde, a29d0905, 81a3d07d

### HDS (Healthcare Data Store)
- **Description:** Alcon's central patient and clinical data repository
- **Responsibilities:** Store patient demographics, appointments, allergy/medication data, surgical measurements
- **Key APIs:** `POST /api/v1/patient/createpatient`, `POST /api/v1/patient/createappointment`, `POST /api/v1/patient/createallergy`, `POST /api/v1/patient/createmedication`
- **Upstream:** Rhapsody (all EHR integrations)
- **Downstream:** Adi Planner, Smart Solutions
- **Source diagrams:** 81a3d07d, 6153733d, 12feed0a

### Smart Solutions (SS)
- **Description:** Alcon's surgical intelligence platform; receives patient demographics + surgery data; sends PDF reports back
- **Responsibilities:** IOL calculation support, surgical planning data, PDF generation
- **Key APIs:** `POST` surgery/patient endpoints; PDF download to EHR
- **Upstream:** Rhapsody (ModMed, Nextech, NextGen mappers)
- **Downstream:** ModMed PDF Upload, Nextech PDF Upload, NextGen PDF Upload (placeholder)
- **Source diagrams:** 81a3d07d, 170f9316, c713116a

### Adi Planner
- **Description:** Alcon's surgical planning application used by surgeons and clinic staff
- **Responsibilities:** IOL calculation, surgical plan creation, post-op outcome tracking
- **Upstream:** EHR (via Rhapsody), ARGOS, IOL Master 700, PentaCAM
- **Downstream:** Alcon Sx Device, EHR (write-back), DICOM Server
- **Source diagrams:** ea4410d8, 04ba2b91, a5a84675

### Clinic Connect (CC)
- **Description:** Alcon's practice management portal; patient and surgery scheduling interface
- **Key APIs:** `POST /Patient`, `GET /Patient`, `POST /Surgery`, `PATCH /Surgery`
- **Business Rule:** EHR-sourced patient fields are read-only in CC UI (lock list enforced on create)
- **Source diagrams:** af4645ab, 1fb94cf8, bbc5290b

### ModMed EHR
- **Data entities:** Patient, Appointment, PDF Upload
- **Auth:** OAuth 2.0 client credentials
- **FHIR support:** R4
- **Source diagrams:** 81a3d07d, 170f9316, 54041170, 9df99d9d

### Nextech EHR
- **Data entities:** Patient, Appointment, PDF Upload
- **Auth:** OAuth + JWT
- **Source diagrams:** 81a3d07d, c713116a, 24274556

### NextGen EHR
- **Data entities:** Patient, Appointment, PDF Upload (placeholder)
- **Auth:** OAuth 2.0, custom JSON (not FHIR-native)
- **Token refresh:** Per-practice, every 5000ms timer
- **Source diagrams:** 81a3d07d, 92c33a93, 859c3938

### AWS Secrets Manager
- **Description:** Stores EHR OAuth credentials; accessed via Java `FetchAWSCreds.fetchSecrets()`
- **Caching:** Transient memory cache per SourceIdentifier; refreshed by 50,000,000ms timer
- **Source diagrams:** 04ca5180, 67baae42, 86659258, 8f91c1c4

### NTT IoT Platform
- **Description:** Edge device management platform; manages Rhapsody container lifecycle
- **Responsibilities:** Deploy, update, monitor Rhapsody containers; boot hook scripts; idempotent config management
- **Source diagrams:** 02db0fde, a29d0905

### HAPI FHIR Server
- **Description:** Open-source FHIR server used in DH Connect integration layer
- **Key route:** `Route_HAPI_PatientData_toHDS` — maps patient + appointment from HAPI FHIR to HDS
- **Source diagrams:** 6153733d

---

## Integration Catalog

### INT-001: EHR → Rhapsody → HDS (Patient + Appointment)
| Attribute | Detail |
|---|---|
| Source | ModMed / Nextech / NextGen EHR |
| Target | HDS |
| Trigger | Timer (cron) or Manual Sync |
| Protocol | HTTPS REST, FHIR R4/STU3/JSON |
| Auth | OAuth 2.0 Bearer Token (per EHR) |
| Error Handling | 401 → token refresh → retry; 500 → error handler → retry (limit 3); exhausted → DLQ |
| Retry | 5 retries, 5000ms delay, linear backoff |
| Source Diagrams | 352099dc, 359e3b9d, 6153733d |

### INT-002: EHR → Rhapsody → Smart Solutions (Patient Demographics)
| Attribute | Detail |
|---|---|
| Source | ModMed / Nextech / NextGen EHR |
| Target | Smart Solutions |
| Trigger | Timer (cron), Manual Sync, or Backfill |
| Protocol | HTTPS REST |
| Auth | OAuth 2.0 / JWT (Alcon V1 Auth Toolkit) |
| Payload | FHIR Patient resource mapped to SS demographics format |
| Error Handling | 401 → JWT/OAuth refresh; 409/422 → Sink (conflict logged); 500 → retry |
| Source Diagrams | 81a3d07d, af4645ab, 170f9316 |

### INT-003: EHR → Rhapsody → Clinic Connect (Surgery)
| Attribute | Detail |
|---|---|
| Source | ModMed / Nextech / NextGen EHR (Appointment events) |
| Target | Clinic Connect Surgery API |
| Trigger | EHR appointment update (lastUpdated poll, 5000ms interval) |
| Key Fields | surgeon, ASC, surgery type, eye, schedule, purpose/reason |
| Idempotency | `correlationId` / `idempotencyKey` on all create/update calls |
| Error Handling | Backoff+jitter retry → DLQ → ops notification |
| Source Diagrams | af4645ab, 1fb94cf8, bbc5290b |

### INT-004: Smart Solutions → Rhapsody → EHR (PDF Upload)
| Attribute | Detail |
|---|---|
| Source | Smart Solutions / HDS (PDF reports) |
| Target | ModMed / Nextech document stores |
| Trigger | SS triggers PDF upload route |
| Steps | Fetch from S3 → validate → map HDS Report → DocumentReference → upload to EHR |
| NextGen status | Placeholder only (R9 in system architecture) |
| Source Diagrams | 54041170, ad1a471c, 81a3d07d |

### INT-005: Rhapsody → HDS (HAPI FHIR Path)
| Attribute | Detail |
|---|---|
| Source | HAPI FHIR Server |
| Target | HDS |
| Route | `DR_IN_HAPI_Planner` → Patient Demo Mapper → `HAPI_HTTP_HDS_CreatePatient` (201) → Appointment Mapper → `HAPI_HTTP_HDS_CreateAppointment` (201) |
| Error Handling | Non-201 responses → Error Queue_HDS |
| Source Diagrams | 6153733d |

### INT-006: EHR → Rhapsody → HDS (Allergy + Medication)
| Attribute | Detail |
|---|---|
| Source | EHR (any supported) |
| Target | HDS |
| APIs | `GET /AllergyIntolerance`, `GET /MedicationStatement`, `POST /api/v1/patient/createallergy`, `POST /api/v1/patient/createmedication` |
| Status | In design (contract TBD for patient context + practice context) |
| Source Diagrams | 12feed0a |

### INT-007: 3P Device → Rhapsody → HDS
| Attribute | Detail |
|---|---|
| Source | 3P ophthalmic devices (IOLMaster 700, Lenstar) via 16 customers / 17 facilities |
| Target | HDS |
| Endpoint | `POST /patientMeasurements` HTTPS port 443 |
| Auth | `x-api-key` header |
| Pipeline | HTTP Server → transportRoute (82.2%) → businessProcessingRoute → Data Transformation → Data to HDS → HDS HTTP Client |
| Known Issue | File descriptor ulimit=1024 causing connection aborts at load; fix: raise to 65,536 |
| Source Diagrams | 53c6469d, 2d8bd871, 90d808c9 |

---

## Data Dictionary

### Patient
| Field | Source | Target | Mapping Notes |
|---|---|---|---|
| `patientId` | ModMed | DHConnect.PatientIdentifier | Direct |
| `dob` | ModMed | DHConnect.DateOfBirth | Normalize to YYYY-MM-DD |
| `gender` | ModMed | DHConnect.Gender | Validate gender codes |
| MRN | All EHRs | FHIR Patient.identifier | Used for dedup search |
| DOB | All EHRs | FHIR Patient.birthDate | Used for dedup search |
| First/Last Name | All EHRs | FHIR Patient.name | Used for dedup search |
| EHR-sourced fields | All EHRs | CC/AP | Read-only lock applied on create |

**Source:** 9df99d9d, af4645ab, ea4410d8

### Surgery / Appointment
| Field | Source | Notes |
|---|---|---|
| `AppointmentType` | EHR | Selection filter; must equal "Surgery" |
| `surgeon` | EHR | Must match allowed list; mapped to CC via mapping table |
| `ASC` (Ambulatory Surgery Center) | EHR | Mapped using mapping table |
| `surgery type` | EHR | Derived from `purpose` + `comment` fields |
| `eye` | EHR | Derived from `purpose` + `comment` fields |
| `correlationId` | Rhapsody (generated) | Idempotency key for CC API calls |
| `pVaultInterface` | Caller property | Controls auth path: `jwt` or `oauth` |
| `pSourceID` | Caller property | Used to key transient token cache |
| `pCallbackRoute` | Caller property | Dynamic router destination post-auth |

**Source:** af4645ab, bbc5290b, 22663015

### Lookup Tables
| Table | Purpose | Key |
|---|---|---|
| `AlconSS_Practice_Details` | Maps orgId → org name, workflow, EMR type, environment | `orgId` |
| Surgeon mapping table | Maps EHR surgeon ID → CC surgeon + ASC | EHR surgeon ID |
| `ManualSync_Common_ClientConfig` | Maps org to router:Destination + correlationID | orgId |
| `*_Common_LocationToFacilityID_Map` | Maps location to facility ID for PDF routing | location |

---

## Business Rules Repository

| Rule ID | Description | Source Diagram | Impacted Systems | Impacted Process |
|---|---|---|---|---|
| BR-001 | AppointmentType must equal "Surgery" to create a surgery record in CC | af4645ab | Rhapsody, Clinic Connect | P-002 Surgery Creation |
| BR-002 | Surgeon must appear in the allowed surgeon list | af4645ab, bbc5290b | Rhapsody, Clinic Connect | P-002, P-003 |
| BR-003 | Surgery reason must match selection policy | 1fb94cf8, bbc5290b | Rhapsody, Clinic Connect | P-002, P-003 |
| BR-004 | EHR-sourced patient fields are locked read-only in CC/AP UI | ea4410d8, af4645ab | Clinic Connect, Adi Planner | P-001 |
| BR-005 | If AppointmentType outside selection criteria, do NOT create Patient in CC/AP | ea4410d8 | Rhapsody, Clinic Connect | P-001 |
| BR-006 | Manual sync adds 90-second delay before downstream routing | 006fba3d, 170f9316 | Rhapsody | P-007 Manual Sync |
| BR-007 | `configName.txt` change on edge device → atomic rewrite of `rhapsody.env` → restart ONLY Rhapsody service | 02db0fde, a29d0905 | NTT IoT, Rhapsody Edge | P-014 |
| BR-008 | If configName unchanged on reboot → no-op (idempotent) | a29d0905 | Rhapsody Edge | P-014 |
| BR-009 | JWT token stored in `transientState.{SourceID}_Token`; reused until 401 or expiry | 22663015, 1ce69bc1 | Rhapsody Auth Toolkit | P-012 |
| BR-010 | AWS Secret Manager cache: credentials served from transient memory; Java fetch only when cache miss | 04ca5180 | Rhapsody, AWS | P-013 |
| BR-011 | Policy rejection (wrong surgery type/surgeon/reason) → FHIR 422 OperationOutcome; no write to CC | bbc5290b | Rhapsody, Clinic Connect | P-003 |
| BR-012 | Surgery cancellation → PATCH surgery status = Canceled in CC | bbc5290b | Clinic Connect | P-003 |
| BR-013 | On retry exhaustion → move to DLQ → notify operations | af4645ab, c713116a | Rhapsody, Ops team | All EHR sync processes |
| BR-014 | 3P device auth: `x-api-key` invalid → 401 response; no downstream routing | 90d808c9 | Rhapsody 3P pipeline | INT-007 |
| BR-015 | PDF upload: NextGen is placeholder only; not implemented | 81a3d07d | Rhapsody, NextGen | INT-004 |
| BR-016 | Patient chart fields (allergy/medication) passed through without clinical interpretation | 12feed0a | Rhapsody, HDS | P-016 |

---

## Decision Log

### DEC-001: Dual Auth Strategy (JWT vs OAuth)
- **Decision:** Support both JWT Bearer and standard OAuth 2.0 client credentials; selection at call time via `pVaultInterface` property
- **Rationale:** Different EHR APIs require different grant types; toolkit must be reusable
- **Impact:** Alcon V1 Auth Toolkit, all EHR routes
- **Source:** 22663015, 1ce69bc1, 4f0c1503

### DEC-002: Host-Mounted Persistent Storage for Rhapsody
- **Decision:** Rhapsody state lives on `/mnt/ebs/rhapsody/` (host path), not in container FS
- **Rationale:** Container FS is ephemeral; state must survive container restarts and lifecycle recreations
- **Impact:** Rhapsody Edge, NTT IoT provisioning
- **Source:** 02db0fde, a29d0905

### DEC-003: 90-Second Delay on Manual Sync
- **Decision:** Add 90-second delay after manual sync trigger before downstream processing
- **Rationale:** *(Not explicitly documented — inferred: allows EHR to finish writing before Rhapsody reads)*
- **Impact:** All manual sync paths (ModMed, Nextech, NextGen, Surgery)
- **Source:** 006fba3d, 170f9316, c713116a
- **⚠️ Assumption:** Rationale inferred; needs verification with engineering team

### DEC-004: EHR Field Lock in Clinic Connect
- **Decision:** Patient fields originating from EHR are locked (read-only) in CC/AP UI
- **Rationale:** EHR is the system of record for demographics; manual edits in CC would create divergence
- **Impact:** Clinic Connect, Adi Planner, patient create payload
- **Source:** ea4410d8, af4645ab

### DEC-005: Idempotency via correlationId
- **Decision:** All create/update calls to Clinic Connect carry a `correlationId` / `idempotencyKey`
- **Rationale:** Prevents duplicate records when retries occur on transient failures
- **Impact:** All surgery and patient create flows
- **Source:** af4645ab, 1fb94cf8

### DEC-006: nextGen PDF Upload as Placeholder
- **Decision:** NextGen PDF upload route (R9) exists in architecture but is not implemented
- **Rationale:** *(Not documented — inferred: NextGen PDF API contract not finalized)*
- **Source:** 81a3d07d
- **⚠️ Assumption:** Needs confirmation on timeline for implementation

---

## Cross-Diagram Relationship Map

### Process → System Mapping
| Process | Systems Involved |
|---|---|
| Patient Intake & Sync | Clinic Connect, Rhapsody, EHR (all), Adi Planner |
| Surgery Creation | EHR (all), Rhapsody, Clinic Connect Surgery API |
| Plan Approval | Adi Planner, Alcon Sx Device, EHR, DICOM |
| Manual Sync | HTTP Client (any), Rhapsody, AlconSS_Practice_Details lookup, EHR |
| Backfill | EHR, Rhapsody, Smart Solutions, HDS |
| PDF Upload | SS/HDS, Rhapsody, ModMed/Nextech document stores |
| Auth Toolkit | Rhapsody, EHR IAM servers, AWS Secrets Manager |
| Edge Provisioning | NTT IoT, EDS, Rhapsody Container, S3, Licensing Server |

### System → System Data Flow
```
NextGen ──────┐
ModMed  ──────┤──→ Rhapsody ──→ HDS ──→ Adi Planner
Nextech ──────┘         │
                        ├──→ Smart Solutions ──→ Alcon Devices
                        │         │
                        │         └──→ Rhapsody ──→ EHR (PDF)
                        │
                        └──→ Clinic Connect ──→ (Surgery Records)
3P Devices ───────────→ Rhapsody ──→ HDS
HAPI FHIR  ───────────→ Rhapsody ──→ HDS
```

### Shared Components Across EHR Integrations
| Component | Used By |
|---|---|
| Alcon V1 Auth Toolkit | ModMed, Nextech, NextGen, 3P devices |
| AWS Secrets Manager | All EHR OAuth credentials |
| `AlconSS_Practice_Details` lookup | All manual sync, timer, backfill routes |
| Manual Sync HTTP endpoint | All EHR types |
| Error Handler + DLQ pattern | All EHR integration routes |
| 90-second delay (manual trigger) | ModMed Surgery, Nextech Surgery, NextGen Surgery |

### EHR Integration Maturity Comparison
| Capability | ModMed | Nextech | NextGen |
|---|---|---|---|
| Patient Sync | ✅ | ✅ | ✅ |
| Surgery Sync | ✅ | ✅ | ✅ |
| Manual Sync | ✅ | ✅ | ✅ |
| Backfill | ✅ | ✅ | ✅ |
| PDF Upload | ✅ | ✅ | ⚠️ Placeholder |
| Post-Op | ✅ (via Rhapsody) | — | — |
| FHIR version | R4 | — | Custom JSON |

---

## Gap Analysis

### Documentation Gaps
| Gap | Location | Priority |
|---|---|---|
| `Customer Offboarding - High Level` uses placeholder node labels (s1–s27) | 944900f6 | High — diagram not readable |
| 90-second delay rationale not documented | 006fba3d, 170f9316 | Medium |
| NextGen PDF Upload (R9) has no implementation timeline | 81a3d07d | Medium |
| `Alcon_IAM_Max_Retry_Limit` value not specified in diagrams | 22663015, 1ce69bc1 | Low |
| `Patient Data to HDS` project (d3707ddd) is empty | d3707ddd | Low |
| 13 projects have zero diagrams (empty shells) | Various | Low — cleanup needed |

### Process Gaps
| Gap | Impact | Recommendation |
|---|---|---|
| No post-op flow documented for Nextech or NextGen | Incomplete clinical loop for 2/3 EHRs | Document or confirm not applicable |
| Patient Chart Field Mapping (allergy/med) API contract TBD | Cannot complete INT-006 | Finalize HDS API contract |
| Surgery cancellation sync not documented for Nextech/NextGen | Risk of stale surgery records in CC | Extend UC 4 coverage to all EHRs |
| No DICOM integration workflow documented | DICOM referenced in architecture but no flow | Document DICOM read/write paths |

### Integration Gaps
| Gap | Impact |
|---|---|
| NextGen PDF Upload (R9) is placeholder | PDFs not returned to NextGen practices |
| HAPI FHIR path (6153733d) lacks error handling detail | Unknown failure behavior |
| Epic EHR referenced in GET Request Foundation E2E workflow (c628bafd) but no Epic integration diagrams exist | Either Epic is future state or diagrams missing |

### Performance Gaps
| Gap | Finding | Action |
|---|---|---|
| File descriptor limit | `ulimit -n = 1,024`; caused 40 connection aborts at load | **Critical: raise to 65,536 immediately** |
| JVM Heap headroom | 65.1% peak at 12 GiB max; 17 GiB RAM available | Increase to 20 GiB for headroom |
| businessProcessingRoute (IOL/Lenstar) | 0 new messages during burst test | Investigate if bottleneck or correct behavior |

### Security / Governance Gaps
| Gap | Priority |
|---|---|
| `client_secret` storage mechanism not documented beyond "Vault/transient memory" | Medium |
| No diagram documents RBAC roles and who can access what | Medium |
| Customer offboarding credential revocation process relies on manual SC engagement | Medium — automate |
| TLS certificate rotation process not documented | Low |

---

## Glossary

| Term | Definition |
|---|---|
| **Adi Planner** | Alcon's surgical planning application for ophthalmic surgery |
| **Adi Clinic Connect** | Alcon's practice management portal (equivalent to Clinic Connect) |
| **ASC** | Ambulatory Surgery Center — where surgery is performed |
| **CC** | Clinic Connect — Alcon's patient and surgery scheduling portal |
| **CP** | Communication Point — Rhapsody inbound/outbound protocol endpoint |
| **DH Connect** | Alcon's healthcare integration platform (formerly Smart Solutions integration layer) |
| **DICOM** | Digital Imaging and Communications in Medicine — standard for medical imaging |
| **DLQ** | Dead Letter Queue — holds messages that failed all retry attempts |
| **EDS** | Edge Device Docker Service — manages Rhapsody containers on edge |
| **EHR** | Electronic Health Record system (ModMed, Nextech, NextGen, etc.) |
| **FHIR** | Fast Healthcare Interoperability Resources — HL7 standard for healthcare data exchange |
| **HDS** | Healthcare Data Store — Alcon's central clinical data repository |
| **IOL** | Intraocular Lens — artificial lens implanted during cataract surgery |
| **MRN** | Medical Record Number — unique patient identifier within an EHR |
| **MuleSoft** | API gateway/proxy used for routing Alcon IAM token requests |
| **NTT IoT** | NTT's IoT platform used to manage Rhapsody edge device lifecycle |
| **OAuth 2.0** | Open Authorization 2.0 — authorization framework used for EHR API access |
| **JWT** | JSON Web Token — signed token used in JWT OAuth grant flow |
| **RBAC** | Role-Based Access Control |
| **Rhapsody** | Integration engine (by Rhapsody Health Solutions) used as middleware |
| **Smart Solutions (SS)** | Alcon's surgical intelligence/analytics platform |
| **SSD-1 through SSD-9** | Rhapsody component model layers (Communication Points through Config) |
| **transientState** | In-memory key-value store within Rhapsody used for token caching |
| **UC** | Use Case — numbered scenarios in the Workstream B diagram series |
| **VA** | Visual Acuity — post-operative measurement of patient vision |
| **WAF** | Web Application Firewall |
