# Email Agent — OOH (Out-of-Hours)
*Agent Spec #01 | v1.0 | April 2026*

**Tags:** Medium Complexity | Work Intake
**Deadline:** Friday 10 April 2026 — Day End

---

## Problem Statement

Outside of business hours, service requests and quote enquiries arrive via email with no one available to action them. Every email sits unread until the following morning — sometimes 12 to 16 hours later — when a service desk operator manually reads it, decides whether it is a job or a quote, creates the record in Joblogic by hand, and attaches any files separately.

**For reactive jobs:** this delay directly causes SLA exposure. The SLA clock should start at the moment the email arrives, not when a human first opens it the next day.

**For quote requests:** enquiries are missed, misclassified, or responded to inconsistently with no pipeline visibility overnight.

---

## What It Does

The agent monitors the inbound email mailbox continuously, including outside business hours. Every arriving email is classified into one of three categories:

- **Log New Job** — a reactive service request requiring a job record in Joblogic
- **Log New Quote** — a quote enquiry requiring a quote record in Joblogic
- **Other** — everything else, flagged for human review with no automated record created

For **Log New Job** emails, the agent extracts all relevant job details (from the email body and/or attachments), validates them against Joblogic, creates the job record, saves the original email as a job note, starts the SLA clock from the email's received timestamp, and sends an acknowledgement to the customer with the job number.

For **Log New Quote** emails, the agent extracts all relevant quote details, validates them against Joblogic, creates the quote record, generates a preliminary AI price estimate labelled as *AI-Generated / Back Office Review Required* (internal draft only, never sent to the customer), and notifies the assigned estimator so they arrive in the morning with the record and draft estimate ready to review.

Both workflows support a configurable **Human-in-the-Loop** mode where a back-office team member reviews and approves a draft record before anything is created in Joblogic.

---

## Key Requirements

| Requirement | Detail |
|-------------|--------|
| Mailbox monitoring | Continuous, including OOH |
| Classification | Every email classified as Log New Job / Log New Quote / Other |
| Joblogic integration | Create Job and Quote records via API |
| Attachment handling | Parse content for entity extraction (jobs only); upload originals to Notes & Attachments tab |
| SLA clock | Must use email received timestamp, not agent processing time |
| Email body as job note | Original email body saved as a note on the created job record |
| LLM price estimate | Generated for quote records; internal draft only, never customer-facing |
| Estimator notification | Triggered for every Log New Quote email |
| Acknowledgement email | Sent to customer with record number after creation |
| Other emails | Flagged for human review; never discarded, no Joblogic record created |
| Human-in-the-loop | Configurable on/off; enables draft review before Joblogic record creation |
| Audit trail | Record data source (body / attachment / both), parsing errors, clarification history |

---

## Out of Scope

- Sending AI-generated price estimates directly to customers
- Processing emails during business hours (separate process)
- Modifying or updating existing Joblogic records (create only)

---

## Technical Architecture

The agent runs on a **LangGraph** graph with a **GPT-4.1 (Azure)** model as the LLM. The master prompt is loaded from **Langfuse** at runtime and combined with the email content and tool definitions before the first model call.

Tool execution follows the standard LangGraph ReAct loop:

```
Master Prompt (from Langfuse)
+ Email content
+ Tool definitions
       │
       ▼
┌──────────────┐
│   GPT-4.1    │  LLM decides: "I need to search for this site"
│   (Azure)    │
└──────┬───────┘
       │ tool_call: mcp_site_search("Sterling Office")
       ▼
┌──────────────┐
│  LangGraph   │  Executes the tool
│  ToolNode    │  via MCP client → Joblogic API
└──────┬───────┘
       │ result: [{ site_auto_id: 18356343, ... }]
       ▼
┌──────────────┐
│   GPT-4.1    │  Sees result, decides: "Got the site, now extract JSON"
│   (again)    │
└──────┬───────┘
       │ Final JSON output
       ▼
Pipeline continues...
```

### Key Architecture Decisions

| Decision | Detail |
|----------|--------|
| LLM | GPT-4.1 via Azure OpenAI |
| Agent framework | LangGraph (ReAct loop with ToolNode) |
| Prompt management | Master prompt stored and versioned in Langfuse; loaded at runtime |
| Tool execution | MCP client bridges LangGraph ToolNode to the Joblogic API |
| Agent output | Structured JSON — extracted entities only, no Joblogic writes |
| Record creation | Handled outside the agent by the Approve & Send flow |

---

## MCP Tools

Tools are invoked by the agent **after classification** during entity extraction and validation. The agent's role is to extract and structure data only — it never writes to Joblogic directly. Record creation happens through a separate Approve & Send flow.

> **Design principle:** `mcp_log_job` and `mcp_log_quote` are intentionally **not** given to the agent. The agent only extracts and structures data. Actual creation of records in Joblogic is triggered later by the back-office Approve & Send flow (or the automated path when HITL is disabled). This ensures a human review gate before anything is committed to the system.

---

### Log New Job — Tools

**`mcp_site_search`**
The most broadly used tool in the job workflow. When an email mentions a site name, building, or address, this tool searches the Joblogic database to resolve it into structured IDs — specifically a `site_auto_id` and `customer_auto_id`. Joblogic uses these IDs internally to link records, so rather than storing a raw address string, the agent resolves the site to the correct existing record. Also shared with the Quote workflow.

**`mcp_get_job_types`**
Fetches the list of valid job type categories from Joblogic (call-out, repair, maintenance, installation, service, survey, commissioning). The agent uses this to validate and match whatever the email describes against the official list, ensuring the `job_type` field in the output is always a recognised Joblogic value — never a free-text guess.

**`mcp_get_sla_priorities`**
Retrieves the available SLA priority codes (EMERG, 4HOUR, 8HOUR, 24HOUR). The agent uses this to translate urgency language read from the email into an official priority code that maps to a real SLA contract in Joblogic.

| Tool | Returns | Used to resolve |
|------|---------|----------------|
| `mcp_site_search` | `site_auto_id`, `customer_auto_id` | Site and Customer |
| `mcp_get_job_types` | List of valid job type values | Job Type |
| `mcp_get_sla_priorities` | List of valid SLA priority codes | Priority |

---

**`mcp_log_job`** *(not given to the agent — called by Approve & Send flow only)*

Creates a new job in the Joblogic helpdesk. Called after human approval (HITL enabled) or after validation (HITL disabled). Never invoked by the agent directly.

- **MCP Endpoint:** `POST /jobs/log`
- **Status:** Live

| Parameter | Type | Mandatory | Description |
|-----------|------|-----------|-------------|
| `site_auto_id` | int | YES | From `mcp_site_search` result |
| `customer_auto_id` | int | YES | From `mcp_site_search` result |
| `job_type_id` | string | YES | `C` = call-out, `R` = repair, `M` = maintenance, `I` = installation, `S` = service |
| `priority_id` | string | YES | `EMERG`, `4HOUR`, `8HOUR`, `24HOUR` |
| `is_emergency` | bool | YES | `true` = danger to life / complete service loss |
| `issue_description` | string | YES | Job description |
| `reporter_name` | string | YES | Who reported the issue |
| `location` | string | NO | Floor/room within the site |
| `work_type` | string | NO | Trade: plumbing, HVAC, electrical, etc. |

---

### Log New Quote — Tools

**`mcp_customer_verify`**
Checks whether the email sender is a recognised Joblogic customer by matching their email address against the database. Internally it calls `mcp_site_search` to perform site resolution as part of the verification. This step is critical for quotes — a formal quotation should only be prepared for a verified, known customer contact.

**`mcp_site_search`**
Shared with the job workflow. Used here to resolve the site referenced in the quote enquiry into a `site_auto_id` and `customer_auto_id`.

| Tool | Returns | Used to resolve |
|------|---------|----------------|
| `mcp_customer_verify` | Customer verification status + record | Customer (by sender email) |
| `mcp_site_search` | `site_auto_id`, `customer_auto_id` | Site |

---

**`mcp_log_quote`** *(not given to the agent — called by Approve & Send flow only)*

Creates a new quote in Joblogic. Called after human approval (HITL enabled) or after validation (HITL disabled). Never invoked by the agent directly.

- **MCP Endpoint:** Not yet available — using mocked stub
- **Status:** Stub

| Parameter | Type | Mandatory | Description |
|-----------|------|-----------|-------------|
| `site_auto_id` | int | YES | From `mcp_site_search` result |
| `customer_auto_id` | int | YES | From `mcp_site_search` result |
| `description` | string | YES | Scope of works |
| `job_type` | string | YES | Type of work |
| `title` | string | YES | Quote title |
| `reporter_name` | string | YES | Requester |
| `priority` | string | NO | `low` / `medium` / `high` |

---

## Overall Classification & Orchestration Flow

Every inbound email passes through a single classification step before any workflow is triggered.

```
Email arrives in mailbox
        │
        ▼
┌──────────────────────┐
│   Classify Email     │
└──────────────────────┘
        │
   ┌────┴──────────────────┐──────────────────┐
   │                       │                  │
   ▼                       ▼                  ▼
Log New Job          Log New Quote          Other
(Workflow 1)         (Workflow 2)      Flag for human
   │                       │            review; no
   ▼                       ▼            record created
Run job flow         Run quote flow
   │                       │
   ▼                       ▼
Create Job           Create Quote
in Joblogic          in Joblogic
```

### Classification Categories

| Category | Description |
|----------|-------------|
| **Log New Job** | A reactive service request — a fault, breakdown, or maintenance task requiring a job record |
| **Log New Quote** | A quote enquiry — a request for pricing or scope assessment requiring a quote record |
| **Other** | Everything else (spam, auto-replies, account queries, chaser emails, etc.) — flagged for human review, no Joblogic record created |

### Classification Rules

- Classification is performed by the LLM on every inbound email before any further processing.
- If the email body is sparse, attachments are checked before a final classification is made.
- A single email can only be classified into **one** category.
- If the agent cannot classify with confidence, the email is placed into **Other** and flagged for human review.
- **Other** emails are never discarded — they are always surfaced to the back-office team.

---

## Workflow 1 — Log New Job

### Goal
Automatically convert a qualifying inbound email into a structured Joblogic job with minimal manual intervention. Job details may come from the email body or from an attached file (PDF, Word, Excel, image).

---

### Field Requirements

| Field | Requirement | Notes |
|-------|-------------|-------|
| Customer | Mandatory | Must match an existing Joblogic customer record |
| Site | Mandatory | Must be a site associated with the validated customer |
| Job Description | Mandatory | Extracted from email body or attachment; AI summarises if lengthy |
| Job Type | Mandatory | Inferred from context or clarified via follow-up |
| Job Owner | System-generated | Assigned automatically by Joblogic rules |
| Date Logged | System-generated | Timestamp of email received (not agent processing time) |
| Customer Order Number | If applicable | Reference or PO number sent by customer |
| Priority | Optional | Inferred from urgency language if present |
| Contact Info | Optional | Extracted from signature, email address, or attachment |
| Attachments | Optional | All attached files retained and linked to the job |
| Job Category | Optional | Details of the job being carried out |
| Job Primary Trade | Optional | Primary trade of the job |
| Reference Number | Optional | Additional internal identifier |

---

### End-to-End Agent Flow

**Step 1 — Ingest Inbound Email**
Receive the full email including metadata (sender, subject, timestamp), body content, and any attached files. This step follows classification — by this point the email has already been identified as a Log New Job email.

**Step 2 — Detect & Parse Content Source**
Determine where the job details reside before extracting entities.

| Scenario | Behaviour |
|----------|-----------|
| Email body as primary source | Body contains sufficient job detail → proceed directly to entity extraction |
| Attachment as primary source | Body is blank or contains only a referral phrase (e.g. "Please see attached") → detect attachment, identify file type, parse content, use as primary source |
| Mixed source | Body has some detail and attachment has supplementary detail → extract from both, merge results (attachment structured data takes priority on conflict), note dual source in audit trail |

**Attachment parsing by file type:**

| File Type | Method | Notes |
|-----------|--------|-------|
| PDF | Text extraction | Includes scanned PDFs (OCR fallback) |
| Word (.docx) | Text extraction | Structured content and tables supported |
| Excel / CSV | Column/row parsing | Field mapping required for non-standard layouts |
| Image (JPG, PNG, TIFF) | OCR | Quality-dependent; low-resolution scans flagged for review |
| Unsupported formats | None | Flagged for manual handling; customer notified |

**Step 3 — Pass Customer & Site Context to Agent**
Pass the relevant Customer and Site Notes to the agent before logging, so site-specific instructions and mandatory field configurations are considered. *(Decision pending — see Open Questions)*

**Step 4 — Extract Key Entities**

| # | Field | Source | Tool |
|---|-------|--------|------|
| 4.1 | Customer | Email body, sender domain match, or attachment header/addressee | `mcp_site_search` |
| 4.2 | Site | Email body or attachment | `mcp_site_search` |
| 4.3 | Job Description | Email body, subject, or attachment narrative | — |
| 4.4 | Job Type | Email body, subject, or attachment | `mcp_get_job_types` |
| 4.5 | Job Owner | AI agent or designated system user | — |
| 4.6 | Customer Order Number | Email body, subject, or attachment reference fields | — |
| 4.7 | Contact Information | Default site contact, sender email, signature, or attachment | — |
| 4.8 | Date Logged | Email received timestamp | — |
| 4.9 | Priority | Inferred from urgency language in body, subject, or attachment | `mcp_get_sla_priorities` |
| 4.10 | Attachments | All attached files retained and linked regardless of whether parsed for data | — |

**Step 5 — Validate Extracted Entities**
Validate all extracted entities against Joblogic records using the tools above. `mcp_site_search` confirms Customer and Site exist and returns their Joblogic IDs. `mcp_get_job_types` confirms the inferred Job Type maps to a valid value. `mcp_get_sla_priorities` confirms the inferred Priority maps to a valid SLA code. Flag fields that could not be confidently extracted or matched.

**Step 6 — Request Clarification if Required**
- If mandatory fields are missing from both email body and attachment, request clarification from the customer.
- If Customer Order Number is configured as mandatory at Customer or Site level, always request it when not provided.
- If an attachment was present but could not be parsed (unsupported or corrupted format), notify the customer and ask them to re-submit in a supported format or within the email body.

**Step 7 — Human-in-the-Loop ENABLED**

| Step | Action |
|------|--------|
| 7.1 | Record the request in the Email Agent interface |
| 7.2 | Save captured details as a **Draft Job** in Email Agent; indicate data source (body / attachment / both) |
| 7.3 | Optionally send draft acknowledgement to customer *(if enabled)* |
| 7.4 | Back-office team reviews the draft with **Proceed** or **Edit** options; parsed attachment content surfaced alongside the original file |
| 7.5 | Back-office user updates draft if required |
| 7.6 | On approval, create the job in Joblogic; save original email body as a job note; SLA clock starts from email received timestamp |
| 7.7 | Provide outbound confirmation email template with **Send** or **Edit** options |
| 7.8 | Update email with official Job Number hyperlinked to the Joblogic record |
| 7.9 | Send reviewed email to customer with Job Number and next steps |

**Step 8 — Human-in-the-Loop DISABLED**

| Step | Action |
|------|--------|
| 8.1 | Once validated, create the job in Joblogic automatically; save original email body as a job note; SLA clock starts from email received timestamp |
| 8.2 | Send confirmation email to customer with Job Number and next steps |

---

### Audit & Traceability Requirements

The system must record for every job:
- Whether data was sourced from the **email body**, an **attachment**, or **both**
- The **original attachment file(s)** linked to the job record in Joblogic
- Any **parsing errors or confidence flags** raised during extraction
- All **clarification requests** sent to the customer and their responses

---

## Workflow 2 — Log New Quote

### Goal
Automatically convert a qualifying inbound email into a structured Joblogic quote with minimal manual intervention. The agent also generates a preliminary AI price estimate for back-office review.

---

### Field Requirements

| Field | Requirement | Notes |
|-------|-------------|-------|
| Customer | Mandatory | Must match an existing Joblogic customer record |
| Site | Mandatory | Must be a site associated with the validated customer |
| Description | Mandatory | Extracted from email body; AI summarises if lengthy |
| Job Type | Mandatory | Inferred from context or clarified via follow-up |
| Quote Owner | System-generated | Assigned automatically by Joblogic rules |
| Date Logged | System-generated | Timestamp of email received (not agent processing time) |
| Expiry Date | Optional | Expiry of the quote |
| Job Category | Optional | Details of the job being carried out |
| Quote Reference Number | Optional | Unique identifier given to the quote |
| Quote Trade | Optional | Primary trade of the job |
| Title | Optional | Quote identifier |
| Priority | Optional | Inferred from urgency language if present |
| Contact Info | Optional | Extracted from signature or email header |
| Attachments | Optional | Attached to the quote record after it is logged |

---

### End-to-End Agent Flow

**Step 1 — Ingest Inbound Email**
Receive the full email including metadata (sender, subject, timestamp), body content, and any attached files. This step follows classification — by this point the email has already been identified as a Log New Quote email.

**Step 2 — Pass Customer & Site Context to Agent**
Pass the relevant Site Notes to the agent before any quote is logged, so site-specific instructions are considered. *(Decision pending — see Open Questions)*

**Step 3 — Extract & Validate Key Entities**

Extraction and validation run together for the quote workflow. `mcp_customer_verify` confirms the sender is a known Joblogic customer by email address and returns the customer record. `mcp_site_search` confirms the site exists and returns its Joblogic IDs.

| # | Field | Source | Tool |
|---|-------|--------|------|
| 3.1 | Customer | Email body or organisation match of sender's email domain | `mcp_customer_verify` |
| 3.2 | Site | Email body | `mcp_site_search` |
| 3.3 | Description | Email body, email subject | — |
| 3.4 | Job Type | Email body, email subject | — |
| 3.5 | Quote Owner | AI agent (system-assigned) | — |
| 3.6 | Job Category | Email body | — |
| 3.7 | Quote Reference Number | Email subject, email body | — |
| 3.8 | Quote Trade | Email subject, email body | — |
| 3.9 | Expiry Date | Email body | — |
| 3.10 | Title | Email body, email subject | — |
| 3.11 | Contact Information | Default site contact, sender's email, email signature | — |
| 3.12 | Date Logged | Email received timestamp | — |
| 3.13 | Priority | Inferred from urgency language in body or subject | — |
| 3.14 | Attachments | Attached files from email — linked to quote record after creation | — |

**Step 4 — Validate Extracted Entities**
Validate all extracted entities against Joblogic records using the tools above. Flag fields that could not be confidently extracted or matched.

**Step 5 — Request Clarification if Required**
If mandatory fields are missing, request clarification from the customer before proceeding.

**Step 6 — Generate AI Price Estimate**
Using the extracted description and job type, generate a preliminary price estimate.
- Labelled as **AI-Generated / Back Office Review Required**
- Attached to the quote record as an **internal draft only**
- Never sent to the customer under any circumstances
- If insufficient scope detail is present to generate a meaningful estimate, the estimate is omitted and flagged for manual pricing

**Step 7 — Human-in-the-Loop ENABLED**

| Step | Action |
|------|--------|
| 7.1 | Record the request in the Email Agent interface as a logged quote |
| 7.2 | Save captured details as a **Draft Quote** in Email Agent before any Joblogic record is created |
| 7.3 | Optionally send draft acknowledgement to customer *(if enabled)* |
| 7.4 | Back-office team reviews the draft (including the AI price estimate) with **Proceed** or **Edit** options |
| 7.5 | Back-office user updates draft if required |
| 7.6 | On approval, create the quote in Joblogic; attach AI price estimate as internal draft |
| 7.7 | Notify the assigned estimator that a new quote record is ready for review |
| 7.8 | Provide outbound confirmation email template with **Send** or **Edit** options |
| 7.9 | Update email with official Quote Number hyperlinked to the Joblogic record |
| 7.10 | Send reviewed email to customer with Quote Number and next steps |

**Step 8 — Human-in-the-Loop DISABLED**

| Step | Action |
|------|--------|
| 8.1 | Once validated, create the quote in Joblogic automatically; attach AI price estimate as internal draft |
| 8.2 | Notify the assigned estimator that a new quote record is ready for review |
| 8.3 | Send confirmation email to customer with Quote Number and next steps |

---

### Audit & Traceability Requirements

The system must record for every quote:
- Any **confidence flags** raised during entity extraction
- All **clarification requests** sent to the customer and their responses
- Whether an **AI price estimate was generated or omitted**, and the reason if omitted

---

## Open Questions

- [ ] Which mailbox / email provider is being monitored? (Exchange, Gmail, IMAP?)
- [ ] What is the Joblogic API authentication method?
- [ ] What contract SLA configuration data is available to the agent?
- [ ] Who is the assigned estimator for quote notifications — a fixed user, round-robin, or per-customer configuration?
- [ ] What counts as "business hours" for the OOH trigger?
- [ ] What is the notification channel for estimators? (Email, Teams, Joblogic notification?)
- [ ] How should Other emails be surfaced to the back-office team — Email Agent interface only, or also forwarded to a specific inbox?
- [ ] How is Customer/Site context passed to the agent (Steps 3/2 in Workflows 1/4) — Joblogic API lookup at runtime, or static notes file?
- [ ] Is Human-in-the-Loop a global toggle or configurable per customer/site?
- [ ] How is the AI price estimate generated — based on Job Type, historical quotes, a pricing rules document, or a combination?
- [ ] Should the AI price estimate be generated for every quote, or only when sufficient scope detail is present?

---

## Notes

*(Add context here as it is provided)*
