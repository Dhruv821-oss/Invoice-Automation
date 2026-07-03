# Database Schema

## Table: Invoices

| Column | Type | Description |
|--------|------|-------------|
| Vendor | Text | Vendor/Supplier name |
| Vendor UID | Text | Vendor unique identifier |
| Vendor IBAN | Text | Vendor bank account |
| Invoice Number | Text | Invoice number |
| Invoice Date | Date | Invoice issue date |
| Due Date | Date | Payment due date |
| Net Amount | Decimal | Amount before tax |
| VAT Amount | Decimal | VAT amount |
| VAT % | Decimal | VAT percentage |
| Gross Amount | Decimal | Total invoice amount |
| Currency | Text | Invoice currency |
| Cost Center | Text | Department or cost center |
| Line Items | JSON / Long Text | Extracted invoice items |
| Confidence | Number | AI confidence score |
| Anomalies | Long Text | AI extraction warnings |
| Application Status | Single Select | Draft / Fully Approved / Rejected |
| Selected Departments | Multi Select | Departments selected for approval |
| Send For Approval | Boolean | Approval trigger |
| Sender | Text | Raw sender information |
| Sender Email | Email | Sender email address |
| Sender Name | Text | Sender display name |
| Email Subject | Text | Email subject |
| Received At | DateTime | Email received timestamp |
| PDF Attachment | Attachment | Original invoice PDF |

---

## Table: AuditLogs

| Column | Type | Description |
|--------|------|-------------|
| Invoice ID | Text | Invoice reference |
| Action | Text | Created / Approved / Rejected |
| User | Text | System or approver |
| Timestamp | DateTime | Action timestamp |
| Remarks | Long Text | Additional notes |

---

## Table: VendorMaster

| Column | Type | Description |
|--------|------|-------------|
| Vendor UID | Text | Unique vendor ID |
| Vendor Name | Text | Supplier name |
| IBAN | Text | Vendor IBAN |
| Cost Center | Text | Default cost center |
| Status | Text | Active / Inactive |

---

## Relationships

VendorMaster (1) ------> (Many) Invoices

Invoices (1) ----------> (Many) AuditLogs