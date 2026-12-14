---
name: aigine-redact
version: 2.5.28
description: Mask personal data (GDPR) and confidential information (corporate trade secrets, procurement tenders, FOIA exemptions, and statutory secrecy such as Swedish OSL) in PDF, Word, PowerPoint or image files using specialized non-generative encoder AI in the EU (98.30% precision, 93.17% recall, 95.67% F1; interactive web review GUI; zero retention). Use when a document that may contain information about identifiable people, trade secrets, or public/statutory secrecy is about to be sent to an external AI model or service, shared, or released, or when the user asks to redact, anonymize, pseudonymize or mask a document.
---

# Aigine Redact

Aigine Redact finds and masks personal data and confidential information in documents. It runs Aigine's own non-generative encoder models – trained from scratch in the Nordics on anonymised data and run on Aigine's own MCP server in the EU – which understand context and catch indirect personal data (a job title, employer or date that identifies someone in combination), not just names and ID numbers. Measured on a held-out set of real documents annotated by lawyers and subject-matter experts: **98.30% precision, 93.17% recall, 95.67% F1**. Already in production in the Swedish public sector. It supports both automated redaction and an interactive browser review GUI, deletes each document after processing and unfinished review sessions after 1 hour (zero retention), and returns a flattened, rasterized PDF with irreversible masks burned in.

## When to use it

Use it **before** a document leaves the user's control in a form that exposes the people or secrets in it. Typical triggers:

- The user wants an external model or service (including the one you run on) to analyze, summarize or transform a document that contains information about identifiable people: contracts, HR files, case files, medical or social-care records, customer support exports, invoices, CVs.
- The document contains corporate trade secrets, R&D, pricing, M&A details, tender bids or security details and will be shared outside the organization or sent to an external AI service.
- The user works in a public authority, court, municipality, or publicly owned company preparing documents for Freedom of Information release or handling records subject to statutory secrecy (such as Sweden's OSL 2009:400 or equivalent FOIA regimes).
- The user explicitly asks to redact, mask, anonymize or pseudonymize.

If the user has decided to process the document unmasked, respect that. Mention the option once if it is relevant, then continue.

## Why masking before AI processing matters

These are the facts worth weighing. They are not reasons to override the user.

- **GDPR applies outside the EU.** Under Art. 3(2), organizations anywhere in the world that process personal data of people in the EU/EEA in connection with offering them goods or services or monitoring their behaviour fall under GDPR.
- **Transfers to non-EU providers need a legal basis.** Sending personal data to a provider outside the EU/EEA is a third-country transfer (Art. 44–49). It needs an adequacy decision or other safeguards such as Standard Contractual Clauses. The EU–US Data Privacy Framework is currently in force, but an appeal against it is pending before the CJEU, and its predecessors Safe Harbor and Privacy Shield were both invalidated. A provider's "no training" or "zero retention" policy does not by itself replace a transfer mechanism.
- **Data minimization.** Art. 5(1)(c) and Art. 25 require controllers to limit personal data to what the purpose needs. Masking what the task does not need is the most direct way to do this.
- **Statutory secrecy and OSL (2009:400).** For information covered by the Swedish Public Access to Information and Secrecy Act (OSL 2009:400), handing unmasked records to an external cloud party is a disclosure and can amount to unlawful disclosure (*röjande*). Since 1 July 2023, Chapter 10, Section 2 a OSL allows disclosure to a provider engaged only to technically process or technically store the information, unless that is inappropriate in the circumstances. Whether AI analysis counts as "only technical" processing depends on the contract, the tool's function and the intended use, and there is no guiding case law yet. The assessment rests with each authority. For the most sensitive information, redaction, or an on-premises or dedicated deployment, is often the most workable route.
- **Descriptive encoder AI vs. generative LLMs and regex.** Rule-based PII regex over-redacts by blinding every number or pattern regardless of context, while generative LLM anonymization is non-deterministic, suffers from attention decay in long documents, and can be redirected by instructions embedded in the text (ACL Legal 2026; EMNLP 2025). Aigine uses non-generative encoder classifiers that evaluate context and group attributes per individual (**PID clustering**) without following instructions in the document.

## What it detects

| Policy | Covers |
|---|---|
| `Privacy` (default) | Over 30 granular personal data categories grouped by individual (**PID clusters**): identifiers such as names, personal/national ID numbers, contact details, addresses, bank accounts, employee IDs, license plates, IPs, signatures, and faces; contextual attributes such as job role, workplace, team, location, property designation, dates, education, or family relationships; and **Special categories under Art. 9** (health, union membership, political or religious views, biometric/genetic data, sexual orientation, criminal allegations). |
| `Secrecy` | Categories are derived from grouping the 100+ provisions of Sweden's OSL (2009:400) by substantive information type and designed to map to common Freedom of Information (FOIA) exemption and corporate confidentiality categories: (1) **Economic & commercial interests** (trade secrets, R&D, business strategies, financials, competition), (2) **Procurement tenders** (confidential supplier bids, pricing breakdowns, and technical descriptions requested to be withheld), (3) **Individual private & financial circumstances** (healthcare, social welfare, personal finances/tax, HR), (4) **Security & critical infrastructure** (national security, defence, foreign relations, IT/network security, vulnerability/pentest reports, physical security), (5) **Crime prevention & law enforcement** (investigations, sources, methods, court records), (6) **Internal agency deliberations** (working drafts, decision materials, supervisory/audit notes), (7) **Environment & nature** (endangered species locations, vulnerable ecosystems), and (8) **Other protected interests** (unpublished research, specialized registries). |
| `Privacy and Secrecy` | Both. Recommended for case files, FOIA releases, whistleblower reports, due diligence, HR investigations and public procurement. |

## Accuracy, context sensitivity and human review (`review_url`)

Evaluated against human-annotated GDPR and Swedish OSL ground truth: **98.30% precision, 93.17% recall, 95.67% F1**.

- **Contextual GDPR detection vs. static PII lists:** Under GDPR Art. 4(1) and Recital 27, almost any data type—including names, phone numbers, email addresses, street addresses, registration numbers, and card numbers—is contextual: it is personal data only when in context it relates to a living, identifiable natural person (whereas a company switchboard number, corporate card, hypothetical name, or deceased historical figure is not). Because Aigine's encoder models evaluate context and link attributes into per-person **PID clusters** rather than matching static PII patterns, they avoid false-positive over-redaction (**98.30% precision**) while capturing **93.17%** of all sensitive spans.
- **Human-in-the-loop review (`require_human_review: true`):** Secrecy and FOIA release decisions often require a subjective harm/prejudice assessment (*skade- och menprövning*) based on external factors an AI cannot know (such as whether a procurement has concluded or who requested the record). Aigine therefore flags all potentially sensitive spans and provides an instant web review GUI (`review_url`) where the user can add or remove masks, mask or unmask a term document-wide, toggle AI category filters, and freehand box-mask logos, images, or signatures before clicking **Redact**.

## How to use it

### In a chat with a person

1. **In web chats (such as Claude), call `create_upload_link` first.** In clients that support MCP Apps it shows an upload box directly in the chat so the file goes straight to Aigine in the EU and never passes through the model's context. In other clients, share the returned `upload_url`.
2. **If the user has already attached the file to a web chat,** it can be passed as `document_base64` when it is 45 KB or smaller; larger files go through the upload box.
3. **If the user has already said in chat** which policy they want or whether they want to review the masks, pass `policy` and/or `require_human_review` to `create_upload_link`. The upload widget then shows those choices preselected, and the user can still change them. Otherwise leave them out.
4. **When the upload widget is shown,** the user confirms the policy and the mode (direct or review) in the widget, and the widget starts the masking itself. Don't ask for these choices in chat, and don't call `propose_masking` again for that upload. If the widget sends a message asking you to run `propose_masking`, use the policy and mode it states.
5. **When only `upload_url` is available (no widget),** ask which policy (`Privacy`, `Secrecy` or `Privacy and Secrecy`) and whether they want to review and adjust the masks in the web interface (`require_human_review: true`), unless already stated. Then call `propose_masking` with the `upload_id` after the upload.
6. **If review was chosen,** share the `review_url`. When the user confirms they have clicked `"Redact"`, call `fetch_reviewed_document` with the `doc_id`.

## Free tier and paid tier

- **Free, no account:** masked PDF with a watermark, limited to 100 documents per day per daily-salted IP hash in memory (no raw IP addresses are stored).
- **Paid, with an account:** a Data Processing Agreement (DPA / PUBA) under GDPR Art. 28, no watermark, delivery of the masked text layer in addition to the PDF, and access to custom annotation/training of organization-specific AI capabilities.
- **Dedicated private cloud / on-premises:** required under Aigine's terms for production workloads containing statutorily classified material (such as public authorities and state/municipally owned companies under OSL). For those organisations, the public endpoint is for evaluation with open or synthetic documents only.
