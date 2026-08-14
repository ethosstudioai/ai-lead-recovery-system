# System Architecture

## Workflow stages

### 1. Intake
Leads can enter from messaging channels, paid ads, web forms, CRM exports, or CSV imports.

### 2. Validation and deduplication
The workflow checks required fields, normalizes contact data, and prevents duplicate processing.

### 3. Eligibility
Rules determine whether the lead can be contacted. This layer can include consent state, opt-out status, previous contact attempts, segment, and business-specific exclusions.

### 4. AI interpretation
An LLM interprets free-text replies and extracts structured signals such as:

- intent
- need
- timing
- objection
- sentiment
- requested next step

### 5. Qualification
Business rules combine AI-extracted information with deterministic criteria to classify the lead.

### 6. Scoring
A configurable score can use engagement, fit, timing, and buying intent.

### 7. Follow-up
Eligible leads can enter a time-based sequence. Any meaningful reply should interrupt the current sequence and trigger re-evaluation.

### 8. CRM synchronization
Important events are written back to the CRM, including status, score, notes, last contact, and next action.

### 9. Scheduling
When appropriate, the workflow can query availability and create a meeting or appointment through a scheduling integration.

### 10. Human handoff
High-intent leads are removed from autonomous follow-up and delivered to a salesperson with context.

## Example state model

`NEW → CONTACTED → ENGAGED → INTERESTED → QUALIFIED → HANDOFF`

Additional terminal or exception states may include:

`OPTED_OUT`, `NOT_ELIGIBLE`, `NO_RESPONSE`, `CLOSED_WON`, `CLOSED_LOST`, `HUMAN_REVIEW`

## Human-in-the-loop principle

Automation should handle repetitive interpretation and routing, while people retain control over exceptions, sensitive conversations, and final commercial decisions.

## Public-repository note

This repository intentionally contains no API keys, production credentials, real customer records, or private workflow exports.
