# Nexvora Proposal & SOW Drafter

An AI-powered application that transforms structured client briefs into professional, editable **Project Proposals and Statements of Work (SOW)**, with validation checks and human approval before document generation.

---

## 1. Project Overview

Preparing business proposals and Statements of Work (SOWs) manually can be time-consuming. Teams need to collect client requirements, define project objectives, describe deliverables, establish timelines, and organize commercial information into a professional document.

The **Nexvora Proposal & SOW Drafter** aims to simplify this process through an AI-assisted drafting workflow.

The application allows a team member to enter a short project brief through a web interface. An AI drafting engine uses the provided information to generate a structured proposal containing the required sections. A validation engine then checks the generated content for missing information, unsupported values, inconsistencies, and potential issues.

A reviewer can edit the generated sections, inspect the validation report, approve the draft, and download the final document in Word and PDF formats.

**Important:** The application generates a first draft for human review. It does not independently approve commercial commitments, pricing, timelines, or legal terms.

---

## 2. Project Objectives

The main objectives are to:

- Automate the initial drafting of project proposals and SOW documents.
- Reduce repetitive manual documentation work.
- Generate consistent proposals using a predefined document template.
- Use AI to convert short project briefs into structured business content.
- Identify missing information and potential inconsistencies.
- Prevent the generation of unsupported prices, dates, and legal terms.
- Provide an editable review interface.
- Generate professional Word and PDF documents after human approval.

---

## 3. Key Features

### 3.1 Structured Project Brief Form

Users can provide the following information:

| Field | Description |
|---|---|
| Client Name | Name of the fictional or authorized client |
| Industry | Client's business industry |
| Project Title | Name of the proposed project |
| Project Goals | Objectives the client wants to achieve |
| Services Required | Build, Grow, Automate, Optimize |
| Scope Notes | Description of the requested work |
| Budget Range | Client-provided budget information |
| Timeline | Expected project duration or dates |
| Payment Terms | Client-provided or approved payment information |

The form uses Pydantic to validate the input structure before the information reaches the drafting engine.

### 3.2 AI-Powered Proposal Generation

The drafting engine processes the submitted project brief and uses an AI language model to generate proposal content.

The generated proposal contains ten sections:

1. Overview
2. Objectives
3. Scope of Work
4. Deliverables
5. Out of Scope
6. Timeline and Milestones
7. Pricing
8. Payment Milestones
9. Assumptions
10. Acceptance

The drafting prompts guide the AI to maintain professional business language and consistent terminology.

Nexvora is described as a business growth and technology company, not an agency.

### 3.3 Validation and Guardrails

The validation module checks generated content before it reaches the final document-generation stage.

Validation checks include:

- Missing or incomplete brief information.
- Unsupported or potentially invented numerical values.
- Missing prices and payment terms.
- Payment percentages that do not add up to 100%.
- Potential conflicts between project scope and timeline.
- Missing confirmation markers.
- Unsupported commitments and guaranteed results.
- Assumptions that need human confirmation.

The validation module generates a report identifying issues that require attention.

### 3.4 Human Review and Approval

The review interface allows a reviewer to:

- View all generated proposal sections.
- Edit individual sections.
- Review missing information.
- Inspect validation warnings.
- Check assumptions and confirmation requirements.
- Approve the proposal after review.

Human approval is mandatory before final document use.

### 3.5 Word and PDF Generation

After approval, the application fills a predefined Word template with the approved proposal content.

The generated documents are available in:

- `.docx` — Editable Microsoft Word document.
- `.pdf` — Shareable PDF document.

The output follows a consistent document structure, including headings, formatting, and section organization.

---

## 4. System Architecture

The application follows a modular architecture that separates the user interface, input processing, AI generation, validation, and document generation.

### Architecture Workflow

```text
                  USER
                    |
                    v
          STREAMLIT FRONTEND
                    |
                    v
           PROJECT BRIEF FORM
                    |
                    v
           PYDANTIC VALIDATION
                    |
                    v
           AI DRAFTING ENGINE
                    |
             +------+------+
             |             |
             v             v
       PROMPT BUILDER   AI MODEL
             |             |
             +------+------+
                    |
                    v
          STRUCTURED PROPOSAL
                    |
                    v
          VALIDATION ENGINE
                    |
                    v
           VALIDATION REPORT
                    |
                    v
            REVIEW INTERFACE
                    |
                    v
             HUMAN APPROVAL
                    |
                    v
          DOCUMENT GENERATOR
                    |
             +------+------+
             |             |
             v             v
          WORD DOCX      PDF
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit Frontend | Collects user input and displays results |
| Pydantic Schema | Validates the structure of submitted briefs |
| Prompt Templates | Defines AI instructions and generation rules |
| Drafting Engine | Sends the brief to the AI model and processes the response |
| Validation Engine | Checks missing information and potential inconsistencies |
| Review Interface | Allows human editing and approval |
| Document Generator | Generates final Word and PDF documents |
| Word Template | Provides the document layout and placeholders |

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| Streamlit | Web application interface |
| Pydantic | Input and structured-data validation |
| Large Language Model (LLM) | AI-powered proposal generation |
| Prompt Engineering | Controls content generation and tone |
| python-docx / docxtpl | Word document generation |
| LibreOffice | PDF conversion, if used |
| Pytest | Automated testing |
| Git and GitHub | Version control and team collaboration |
| python-dotenv | Environment variable management |

The exact AI provider and model can be configured according to the team's implementation.

---

## 6. Project Directory Structure

```text
nexvora-proposal-drafter/
│
├── app.py
│
├── frontend/
│   ├── __init__.py
│   ├── brief_form.py
│   └── review_screen.py
│
├── backend/
│   ├── __init__.py
│   ├── input_schema.py
│   ├── drafting_engine.py
│   ├── prompt_templates.py
│   ├── validation.py
│   └── document_generator.py
│
├── templates/
│   └── nexvora_template.docx
│
├── tests/
│   ├── test_validation.py
│   └── test_briefs.json
│
├── generated_documents/
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

### Directory Explanation

**app.py**

Main entry point of the Streamlit application. It initializes the interface and connects the different application components.

**frontend/**

Contains the user-facing components.

- `brief_form.py`: Collects project information.
- `review_screen.py`: Displays generated content and validation results and supports editing and approval.

**backend/**

Contains the application's processing logic.

- `input_schema.py`: Defines the Pydantic model for the project brief.
- `drafting_engine.py`: Handles AI-based content generation.
- `prompt_templates.py`: Stores the prompts used to generate proposal sections.
- `validation.py`: Implements validation rules and produces a validation report.
- `document_generator.py`: Creates the final Word and PDF documents.

**templates/**

Stores the Word document template used to generate proposals.

**tests/**

Contains test briefs and automated tests for validation and other application components.

**generated_documents/**

Stores generated proposal documents locally during development.

---

## 7. Application Workflow

### Step 1: Enter Project Information

The user opens the Streamlit application and enters the project details through the brief form.

### Step 2: Validate Input

The submitted data is processed using the Pydantic schema.

Invalid or incomplete required fields are reported to the user.

Optional missing information is retained as unavailable rather than replaced with invented values.

### Step 3: Generate Proposal Content

The validated brief is passed to the drafting engine.

The engine combines the brief with predefined prompts and sends the request to the configured AI model.

The AI generates structured content for all ten proposal sections.

### Step 4: Validate the Generated Draft

The generated proposal is passed to the validation module.

The module checks:

- Missing information.
- Unsupported values.
- Payment percentage consistency.
- Timeline and scope conflicts.
- Confirmation requirements.
- Potentially unsupported commitments.

The system creates a validation report containing warnings and items that require human attention.

### Step 5: Review and Edit

The reviewer sees the generated proposal and validation report.

The reviewer can modify individual sections and resolve outstanding issues.

### Step 6: Approve the Proposal

The reviewer marks the draft as approved after completing the required checks.

The system should not generate a final approved document before this approval step.

### Step 7: Generate Documents

The approved proposal data is inserted into the Word template.

The system generates a `.docx` file and converts it into a `.pdf` file when PDF conversion is configured.

### Step 8: Download

The reviewer downloads the final documents.

---

## 8. Safety and Validation Rules

Accuracy and responsible content generation are essential requirements.

The application follows these rules:

### No Invented Pricing

The AI must never generate a price that was not supplied in the brief or an approved Nexvora reference.

If pricing information is unavailable, the pricing section must display:

`[TO BE CONFIRMED]`

### No Invented Dates

The AI must not create project start dates, completion dates, or milestone dates without sufficient source information.

### No Invented Legal Terms

Legal clauses and contractual terms must come from approved information. The AI must not independently create or modify legal commitments.

### Missing Information

Any missing information that is necessary for the proposal must be clearly identified using:

`[TO BE CONFIRMED]`

### Assumption Tracking

Every assumption made during drafting must be listed in the assumptions section for human review.

### Payment Validation

Payment percentages must be checked for mathematical consistency. If the supplied or generated payment schedule does not total 100%, the system must flag it.

### Timeline and Scope Validation

The system should flag potential conflicts between project requirements, scope size, and the proposed timeline.

### Human Approval

Every generated proposal requires human review before it is used.

### Confidentiality

- Use fictional clients for project tests and demonstrations.
- Do not include real client prices or contract terms in test data.
- Store API keys in environment variables.
- Never commit `.env` files or credentials to GitHub.

---

## 9. Installation and Setup

### Prerequisites

Before running the application, install:

- Python 
