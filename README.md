# n8n AI Feedback Classifier

An AI-powered n8n workflow that automatically collects customer feedback via a form, classifies it using Google Gemini, stores each submission in the corresponding Airtable table, and sends an automated Gmail acknowledgment for complaints.

The workflow classifies customer feedback into:

- **Complaint** (`Complain`)
- **Compliment** (`Compliment`)
- **Feature Request** (`Feature Addition Request`)

## Tech Stack

- **n8n** — Workflow automation & form trigger
- **Google Gemini** (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) — LLM powering the AI Agent classifier
- **Airtable** — Structured storage across category-specific tables
- **Gmail** — Automated email response for complaints

## Workflow

```text
On form submission ─┬─▶ AI Agent (Google Gemini Chat Model) ─┐
                    │                                        ▼
                    └────────────────────────────────────▶ Merge ─▶ Switch ─┬─▶ Airtable (Complain) ─▶ Gmail (Send a message)
                                                                            ├─▶ Airtable (Compliment)
                                                                            └─▶ Airtable (Feature Addition Request)
```

### Step-by-Step Breakdown

1. **Form Submission (`On form submission`)**:
   Collects user input through an n8n Form Trigger (`User Feedback Form`) with the following required fields:
   - `Full Name` (text)
   - `Email ` (email)
   - `Contact` (number)
   - `Feedback` (text)
2. **AI Classification (`AI Agent` + `Google Gemini Chat Model`)**:
   Analyzes the submitted `Feedback` text and returns exactly one category label:
   - `Complain` — dissatisfaction with an existing product or service
   - `Compliment` — praise, satisfaction, or appreciation
   - `Feature Addition Request` — suggestion for a new feature, enhancement, or improvement
3. **Data Merge (`Merge`)**:
   Combines the original form submission fields with the AI Agent's classification output by position (`combineByPosition`).
4. **Routing (`Switch`)**:
   Evaluates `{{ $json.output }}` using case-sensitive string matching and routes the submission to the matching Airtable branch.
5. **Storage (`Airtable`)**:
   Creates a record (`Full Name`, `Email`, `Contact`, `Feedback`) inside the `Customer feedback` base in the corresponding table:
   - `Complain`
   - `Compliment`
   - `Feature Addition Request`
6. **Email Notification (`Send a message` via Gmail)**:
   Triggered on the **Complain** branch after the Airtable record is created, sending a follow-up apology email (`Subject: Complaint Respond`) to the customer's submitted email address.

## Repository Contents

- `Feedback Form.json` — Exported n8n workflow ready to import
- `README.md` — Project documentation

## Setup & Usage

1. Open your **n8n** instance and create a new workflow.
2. Click **Import from File** and select `Feedback Form.json`.
3. Configure your own credentials in n8n for:
   - **Google Gemini (PaLM) API** (linked to `Google Gemini Chat Model`)
   - **Airtable Personal Access Token** (linked to the `Complain`, `Compliment`, and `Feature Addition Request` nodes)
   - **Gmail OAuth2** (linked to `Send a message`)
4. Update the Airtable **Base** (`Customer feedback`) and **Tables** (`Complain`, `Compliment`, `Feature Addition Request`) to match your own Airtable workspace with columns: `Full Name`, `Email`, `Contact`, and `Feedback`.
5. **Activate** the workflow and share the generated n8n Form URL to start collecting and classifying feedback.
