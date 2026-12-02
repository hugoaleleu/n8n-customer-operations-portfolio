# Customer Operations & AI Automation Portfolio
I build practical AI workflows around customer-facing work: understanding requests, keeping track of actions and making follow-up easier to manage.
This portfolio presents three projects built with n8n and OpenAI. It describes their purpose, behavior and limitations. The complete implementations remain private.
## Meeting Assistant — Task Ownership Follow-up
### The problem
Meeting notes can record an action without establishing who will take responsibility. Extracting a task does not resolve missing or disputed ownership.
### What I built
I extended an initial meeting-summary assistant into a task ownership workflow. It extracts action items from meeting notes or transcripts, records them in Google Sheets and prepares clarification drafts for the appropriate team when an individual owner is missing.
Email replies can then be processed to update the action tracker. Confirmation or further clarification messages are prepared as drafts for human review.
```mermaid
flowchart LR    
A[Meeting notes or transcript] --> B[Structured action items]    
B --> C[Action tracker]    
C --> D[Ownership clarification draft]    
D --> E[Human review and sending]    
E --> F[Team reply]    
F --> G[Automatic tracker update]    
G --> H[Follow-up draft for review]
```
### Behaviors exercised in development
- Recording tasks with confirmed owners and tasks needing clarification.
- Routing clarification to a configured team recipient.
- Processing a new ownership confirmation.
- Handling explicit ownership withdrawal and replies with no ownership update.
- Skipping previously processed messages and avoiding repeated task entries in tested scenarios.
- Recording generated drafts and processed replies for traceability.
### Project progression
**Version 1:** meeting summaries, decisions, action items and follow-up drafts.
**Version 2:** ownership clarification, email reply processing, automatic action-tracker updates and recovery checks.
### Tools
n8n, OpenAI, Gmail and Google Sheets.
### Limits
This is a portfolio prototype demonstrated with fictional scenarios. AI interpretation can be wrong. Outgoing emails remain drafts for human review; tracker updates occur automatically after classification. Testing does not establish production reliability or guarantee that every failure, duplicate or ambiguous reply is handled. There is no claim of measured business savings or a live customer deployment.
## Customer Success AI Copilot
### The problem
Answering an account question can require finding customer information and reviewing related orders across records.
### What I built
A conversational assistant that retrieves customer and order information from structured tables and uses it to help answer account-related questions.
### Tools
n8n, OpenAI and n8n Data Tables.
### Limits
The demonstration uses fictional data. Answers and calculations require review. The prototype is not a production customer-data service and does not independently establish customer satisfaction or churn risk.
## Customer Onboarding Journey

### The problem
Customers often have to repeat information they have already explained, while staff inherit incomplete context and unclear next steps. Generic onboarding can make customers feel unheard and make handovers harder to manage.

### What I am building
A personal n8n prototype that turns a customer's goal and optional existing notes into an editable, actionable onboarding brief. Customers review the extracted requirements, answer relevant clarification questions and confirm the revised brief before staff proceed.

The central case workspace brings together review progress, outcomes, owners and next actions. Staff can reopen a case, review its history, prepare an offer, record verified payment information and hand the case over to another colleague.

### Journey and capabilities
- Optional context sharing, with permission for AI analysis and explanations of the purpose.
- Structured requirements with supporting source excerpts and checks before customer review.
- Customer corrections and a revised brief, including unresolved questions and proposed company actions.
- Staff review states: in progress, blocked or completed, with an outcome and next action owner.
- Proposal preparation with a summary of understood needs, product or service link, price, terms and why the offer fits.
- Gmail draft creation and sent-message verification branches; outgoing messages require human review and manual sending.
- Manual recording of payment checks, customer responses, contact pauses and ownership transfers.
- Shared case history and a downloadable handover file for continuity between employees.
- Separate delivery/setup and customer-success handover records; payment alone does not mark onboarding complete.
- A separate daily checker designed to identify due seven-day follow-ups and prepare drafts for review after payment checks.

Customer needs -> editable brief -> customer confirmation -> staff review -> proposal draft -> verified sending -> payment check -> delivery and handover. The saved case history connects these interactions over time.

### My approach and contribution
I defined the customer journey and iterated on the requirements using my customer-facing experience: make sharing information easy, explain why it is useful, retain actionable context, and give staff clear next steps. I used AI assistance during implementation and review. This is a learning project, not a client deployment.

### Tools
n8n, OpenAI, n8n Data Tables and Gmail integrations.

### What has been checked
The central workspace was tested with a fictional case: reopening it, displaying previous review events, opening the proposal form and downloading its complete history. Fourteen local logic checks passed, and the JavaScript in 22 Code nodes passed syntax checks. The AI intake path was tested in the earlier version but has not been rerun end-to-end after consolidation.

### Current limits
This remains a private local prototype. Gmail operations still require reconnection and live testing; the daily checker is inactive. Payment verification and customer-response recording are manual. There is no live payment-provider integration, automatic inbound-reply processing or company-specific onboarding policy configured. Staff access controls, broader error recovery and concurrency handling still need work before deployment. AI evidence matching checks source presence, not the correctness of every interpretation. No measured conversion increase or time saving is claimed.

Only this project presentation is public. Full workflows, prompts, code, detailed settings and private case records remain private.

## My contribution
I built and iterated on the workflows, configured the integrations and structured outputs, developed the ownership-handling rules, investigated failures and tested the main scenarios. These projects combine my customer-facing experience with practical learning in AI and workflow automation.
## What is shared here
This repository contains project presentations and a [limited executable n8n sample](samples/meeting-id/). The sample shares only meeting-reference generation, with fictional input, documentation and reproducible checks.
[Watch the Meeting Assistant demonstration](https://youtu.be/KZvan5m0iZc).
The complete workflow exports, AI prompts, detailed integration configuration, credentials, private correspondence and execution records remain private. No rights to the private implementation are granted by this presentation. Access to private implementation material is considered separately.
