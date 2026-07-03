# 🤖 AI Invoice Automation Workflow

> An end-to-end AI-powered invoice processing and approval system built using **n8n**, **Google Gemini**, **NocoDB**, and **Gmail**.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-red)
![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-blue)
![NocoDB](https://img.shields.io/badge/NocoDB-Database-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

# 📌 Project Overview

Organizations receive hundreds of invoices from vendors every month through email. Manually downloading attachments, entering invoice details, validating information, assigning approvers, and maintaining audit logs is repetitive and error-prone.

This project automates the complete invoice processing pipeline using Artificial Intelligence and Workflow Automation while keeping humans in control of the approval process.

The solution automatically:

- 📧 Monitors an email inbox
- 📄 Downloads invoice PDF attachments
- 🧠 Extracts structured invoice data using Google Gemini
- ✅ Cleans and validates extracted data
- 🗄️ Stores invoices in NocoDB
- 👨‍💼 Supports manual verification
- 📬 Sends invoices for approval
- ✔️ Updates invoice status
- 📝 Maintains audit logs

---

# 🎯 Objectives

The primary objective of this project is to build an enterprise-ready AI workflow capable of:

- Reducing manual invoice processing effort
- Improving invoice extraction accuracy
- Supporting human review before financial approval
- Maintaining complete auditability
- Demonstrating scalable workflow automation using n8n

---

# 🚀 Features

## Email Monitoring

- Gmail Trigger
- Detects new incoming emails
- Filters only PDF attachments
- Captures sender metadata

---

## AI Invoice Extraction

Google Gemini 2.5 Flash extracts:

- Vendor Name
- Vendor UID
- Vendor IBAN
- Invoice Number
- Invoice Date
- Due Date
- Net Amount
- VAT Amount
- VAT %
- Gross Amount
- Currency
- Cost Center
- Line Items
- Confidence Score
- Extraction Anomalies

---

## Data Validation

The workflow performs:

- Safe JSON Parsing
- Numeric Conversion
- Empty Line Item Removal
- Email Metadata Extraction
- Missing Value Handling
- Default Workflow Values

---

## Database Storage

Invoices are stored in NocoDB with:

- Structured fields
- Original PDF attachment
- Workflow status
- Email metadata
- Confidence score

---

## Manual Review

Business users can:

- Review extracted values
- Edit incorrect fields
- Select departments
- Enable approval

---

## Approval Workflow

A separate workflow:

- Checks pending approvals
- Sends approval notifications
- Updates invoice status
- Creates audit logs

---

# 🏗️ System Architecture

```

Supplier Email
│
▼
Gmail Trigger
│
▼
Extract PDF Text
│
▼
Google Gemini
│
▼
JavaScript Validation
│
▼
NocoDB (Invoices)
│
▼
Manual Review
│
▼
Approval Workflow
│
▼
Audit Logs

```

---

# ⚙️ Technology Stack

| Technology | Purpose |
|------------|----------|
| n8n Cloud | Workflow Automation |
| Google Gemini 2.5 Flash | AI Invoice Extraction |
| Gmail API | Email Monitoring |
| NocoDB | Database |
| JavaScript | Validation Logic |
| OAuth | Authentication |

---

# 📂 Project Structure

```

invoice-automation/

├── workflows/
│ ├── invoice_processing_workflow.json
│ └── invoice_approval_workflow.json
│
├── prompts/
│ ├── invoice_extraction_prompt.txt
│ └── approval_prompt.txt
│
├── database/
│ ├── schema.md
│ ├── invoices_table.png
│ ├── auditlogs_table.png
│ └── vendormaster_table.png
│
├── sample_data/
│ ├── invoices/
│ └── expected_output/
│
├── scripts/
│ └── clean_invoice.js
│
├── docs/
│ ├── architecture.png
│ ├── workflow.png
│ ├── database_design.png
│ └── screenshots/
│
├── README.md
├── .env.example
└── LICENSE

```

---

# 🔄 Workflow 1 – Invoice Processing

The first workflow performs invoice ingestion and extraction.

## Steps

1. Gmail Trigger monitors inbox.
2. Download PDF attachment.
3. Extract text from PDF.
4. Send text to Google Gemini.
5. Receive structured JSON.
6. Validate data.
7. Create invoice record.
8. Store invoice in NocoDB.

---

# 🔄 Workflow 2 – Approval Workflow

The approval workflow runs periodically.

Steps:

1. Schedule Trigger
2. Retrieve invoices

```

Status = Draft

AND

Send For Approval = True

```

3. Send approval notification

4. Update status

```

Fully Approved

or

Rejected

```

5. Write Audit Log

---

# 📊 Database Design

## Invoices

| Column |
|----------|
| Vendor |
| Vendor UID |
| Vendor IBAN |
| Invoice Number |
| Invoice Date |
| Due Date |
| Net Amount |
| VAT Amount |
| VAT % |
| Gross Amount |
| Currency |
| Cost Center |
| Line Items |
| Confidence |
| Anomalies |
| Application Status |
| Selected Departments |
| Send For Approval |
| Sender |
| Sender Email |
| Sender Name |
| Email Subject |
| Received At |
| PDF Attachment |

---

## AuditLogs

| Column |
|----------|
| Invoice ID |
| Action |
| User |
| Timestamp |
| Remarks |

---

## VendorMaster

| Column |
|----------|
| Vendor UID |
| Vendor Name |
| IBAN |
| Cost Center |
| Status |

---

# 🤖 AI Prompt Engineering

Google Gemini receives invoice text together with a carefully engineered prompt.

The prompt instructs the model to:

- Extract only required fields
- Return valid JSON
- Avoid hallucinations
- Return null for missing values
- Include confidence score
- Detect anomalies

---

# 🧹 Validation Logic

JavaScript performs:

✔ Safe JSON parsing

✔ Number conversion

✔ Empty line removal

✔ Email metadata extraction

✔ Default values

✔ Output normalization

---

# 📧 Email Metadata

The workflow stores:

- Sender
- Sender Email
- Sender Name
- Subject
- Received Time

---

# 📈 Error Handling

The workflow gracefully handles:

- Invalid JSON
- Missing fields
- Empty PDFs
- Invalid numbers
- Missing attachments
- API failures

---

# 🔐 Security

The solution follows secure practices:

- OAuth Authentication
- Environment Variables
- No API Keys stored in code
- Human approval before financial action

---

# 📈 Scalability

The architecture is modular.

Possible production improvements:

- Queue Processing
- OCR Support
- Multi-language invoices
- ERP Integration
- SAP Integration
- Oracle Integration
- Slack Notifications
- Microsoft Teams
- AI Fraud Detection
- Analytics Dashboard

---

# ⭐ Bonus Features Implemented

✅ Duplicate Invoice Detection

✅ Vendor Validation

✅ Confidence Based Review

✅ Audit Logging


---
<img width="1757" height="735" alt="Invoice Approval Workflow" src="https://github.com/user-attachments/assets/a8a36064-837d-467d-829a-1b7e2b438841" />
<img width="1830" height="707" alt="Invoice Processing Workflow" src="https://github.com/user-attachments/assets/4c6197da-c372-4d76-bf3f-9e97c0844f61" />
<img width="1803" height="717" alt="Vendor Validation" src="https://github.com/user-attachments/assets/1a880188-c75b-479f-aaaa-3e1d27bbdcbf" />
<img width="1830" height="961" alt="nacodb" src="https://github.com/user-attachments/assets/aa59b18d-7c44-44a2-aecc-77141ae1a60c" />
<img width="1555" height="380" alt="nacodb2" src="https://github.com/user-attachments/assets/68531730-3078-47f5-9982-df6aa82ca73f" />
<img width="1547" height="461" alt="nacodb3" src="https://github.com/user-attachments/assets/ef1d5686-5c38-4aca-924a-182076a155a8" />



# 🧪 Testing

The workflow was tested using multiple invoices with different currencies.

| Invoice | Currency |
|-----------|-----------|
| INV-2026-0482 | USD |
| INV-2026-8812 | EUR |
| VTX-99210 | GBP |

The extracted JSON is available under:

```

sample_data/expected_output/

```

---

# 🌍 Environment Variables

Create

```

.env

```

Example

```env
GEMINI_API_KEY=

GMAIL_CLIENT_ID=

GMAIL_CLIENT_SECRET=

GMAIL_REFRESH_TOKEN=

NOCODB_URL=

NOCODB_API_TOKEN=
```

---

# ▶️ How to Run

1. Clone repository

```

git clone https://github.com/yourusername/invoice-automation.git

```

2. Import workflows into n8n

3. Configure credentials

- Gmail
- Gemini
- NocoDB

4. Execute workflow

5. Send a sample invoice email

6. Verify data in NocoDB

---

# 📸 Screenshots

Project screenshots are available under

```

docs/screenshots/

```

Including:

- n8n Workflow
- Invoice Table
- Approval Workflow
- Database Design

---

# 📹 Demo Video

The demonstration includes:

- Invoice ingestion
- AI extraction
- Validation
- Database insertion
- Manual review
- Approval workflow
- Audit logs

---

# 🔮 Future Improvements

- OCR for scanned invoices
- AI fraud detection
- SAP integration
- ERP connectors
- Multi-language support
- Role-based access
- AI approval recommendation
- Dashboard analytics

---

# 👨‍💻 Author

**Dhruv Saxena**

B.Tech – Computer Science & Engineering (AI & ML)

AI | Machine Learning | LLMs | Workflow Automation | Generative AI

---


