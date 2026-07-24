# Mermaid Knowledge Base Generator Prompt

> Saved: 2026-05-31. Enterprise Knowledge Architect workflow for generating a structured KB from all Mermaid diagrams.

## Objective

Connect to my Mermaid workspace and automatically generate a comprehensive, searchable knowledge base from all available Mermaid diagrams.

The goal is to transform visual architecture, process flows, system diagrams, user journeys, data models, integrations, and workflows into structured documentation that can be used for:

* Product Management
* Business Analysis
* Solution Architecture
* Project Management
* Developer Onboarding
* Process Improvement
* AI Context Generation

## Phase Execution Plan

| Phase | Model | Effort | Purpose |
|---|---|---|---|
| Phase 1: Discovery & Inventory | Sonnet 4.6 | Low | Enumerate and categorize diagrams |
| Phase 2: Diagram Analysis | Sonnet 4.6 | Medium | Extract entities, systems, processes, APIs, and business rules |
| Phase 3: Knowledge Base Generation | Sonnet 4.6 | Medium | Generate structured documentation |
| Phase 4: Cross-Diagram Relationship Mapping | Sonnet 4.6 | High | Infer dependencies, integrations, and relationships |
| Phase 5: Gap Analysis | Sonnet 4.6 | High | Identify missing documentation, ownership, and risks |
| Phase 6: AI-Optimized Output | Sonnet 4.6 | Medium | Produce AI-ready context files and repositories |
| Final Review & Consolidation | Opus (optional) | High | Executive-level synthesis and validation |

## Phase 1: Discover and Inventory

1. Connect to Mermaid account/workspace.
2. Enumerate all available diagrams.
3. Group diagrams by: Product / System / Business Domain / Functional Area / Team / Project
4. Create a diagram inventory containing: Diagram Name, Type, Last Modified Date, Related Systems, Related Business Processes, Key Stakeholders

## Phase 2: Analyze Every Diagram

For each Mermaid diagram extract:
* Purpose, Scope, Business Objective
* Actors, Systems, Data Sources, Data Destinations
* APIs, Integrations, Dependencies
* Inputs, Outputs, Business Rules, Decision Points
* Exceptions, Risks, Assumptions

Identify: Missing documentation, Ambiguous flows, Duplicate processes, Bottlenecks, Integration gaps, Unclear ownership

## Phase 3: Generate Knowledge Base

Hierarchy: Knowledge Base > Executive Summary > Business Domains > Products > Systems > Processes

For every process include: Purpose, Business Value, E2E Workflow, Stakeholders, Process Steps, Inputs, Outputs, Dependencies, Related Diagrams, Metrics/KPIs, Risks, Improvement Opportunities

### System Catalog
For each system: Description, Responsibilities, Upstream/Downstream Systems, APIs, Data Contracts, Dependencies, Owner

### Integration Catalog
For each integration: Source System, Target System, API Route, Trigger, Payload Summary, Error Handling, Retry Logic, Monitoring Requirements

### Data Dictionary
Entities, Attributes, Relationships, Data Ownership, Validation Rules

### Business Rules Repository
Rule ID, Rule Description, Source Diagram, Impacted Systems, Impacted Process

### Decision Log
All decision points and routing logic.

### Glossary
Acronyms, Business Terms, Technical Terms, Product Terminology

## Phase 4: Cross-Diagram Relationship Mapping

Build maps: Process-to-System, System-to-System, Product-to-Process, API-to-Process, Data Flow

Identify: Shared components, Reusable services, Common workflows, Redundant capabilities

## Phase 5: Gap Analysis

Sections: Documentation Gaps, Process Gaps, Integration Gaps, Data Gaps, Governance Gaps, Security Concerns, Compliance Concerns

## Phase 6: AI-Optimized Output

Generate:
1. Executive Summary
2. Product Knowledge Base
3. Business Process Repository
4. System Architecture Repository
5. Integration Repository
6. Data Dictionary
7. Stakeholder Map
8. RACI Matrix (when ownership can be inferred)
9. API Catalog
10. Glossary
11. AI Context File (single markdown optimized for Claude/ChatGPT/Gemini/Cursor/Windsurf/Copilot)

## Output Requirements

* Markdown format
* Preserve traceability back to source diagrams
* Include diagram references in every section
* Create internal links between related topics
* Use tables wherever useful
* Deduplicate repeated information
* Highlight assumptions separately from facts
* Clearly identify inferred vs. explicitly documented information
* Process diagrams incrementally to avoid context loss
* Save progress after each diagram and each phase
* Maintain a master index linking all generated artifacts
