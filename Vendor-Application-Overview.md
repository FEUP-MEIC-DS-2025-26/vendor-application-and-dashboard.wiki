# 🏗️ Vendor Application Overview

## 1. Purpose  
The **Vendor Application** feature enables producers to formally apply to become verified vendors within the marketplace.  
It serves as the foundation of the Fairtrade onboarding flow — connecting sustainable producers with conscious buyers.  

This module ensures transparency, structured verification, and a clear communication channel between producers and admins.

---

## 2. Objectives
- Provide an intuitive form for producers to submit their **business and certification data**.  
- Guide producers through a **progressive onboarding** experience (with completion bar).  
- Ensure smooth **document uploads and status tracking**.  
- Allow **admins** to efficiently review, verify, and approve/reject applications.  
- Maintain strong **traceability** for certifications and compliance checks.  

---

## 3. User Roles

| Role | Responsibilities |
|------|-------------------|
| **Producer** | Fills in business profile, uploads certificates, submits application |
| **Admin** | Reviews applications, verifies documents, manages statuses |
| **System** | Sends email notifications, handles uploads, and tracks progress |

---

## 4. User Flow Diagram

```text
┌──────────────────────────┐
│ Producer accesses Vendor │
│ Application page         │
└────────────┬─────────────┘
             ↓
   Fills in business details
             ↓
  Uploads logo + certification
             ↓
  Progress bar updates (50%, 75%, etc.)
             ↓
   Clicks “Submit Application”
             ↓
┌──────────────────────────┐
│ Status = Pending         │
│ Email confirmation sent  │
└────────────┬─────────────┘
             ↓
     [Admin Review Process]
             ↓
┌────────────────────────────────┐
│ Admin marks:                   │
│  → Under Review                 │
│  → Approved                     │
│  → Rejected                     │
└────────────────────────────────┘
             ↓
Email notification sent to producer
```

---

## 5. Application States

| State | Description | Trigger |
|--------|--------------|----------|
| **Draft** | Producer is filling out the form | Auto-save or manual draft |
| **Pending Verification** | Submitted, awaiting review | User submits form |
| **Under Review** | Admin is assessing data | Admin updates status |
| **Approved** | Application accepted | Admin approves |
| **Rejected** | Application declined | Admin rejects |

---

## 6. Core Form Fields

| Field | Type | Validation | Description |
|--------|------|-------------|--------------|
| Business Name | Text | Required, min 3 chars | Official vendor name |
| Country | Dropdown | Required | ISO country list |
| Description / Story | Text area | Optional, max 2000 chars | Tells the brand’s story |
| Contact Email | Email | Required, valid format | Used for communication |
| Logo | File upload | Optional, JPG/PNG max 2MB | Company logo |
| Fairtrade Certificate | File upload | Required, PDF/JPG max 10MB | Proof of certification |
| Supporting Documents | File upload | Optional | Additional documentation |
| Social Impact | Text area | Optional | Highlights environmental or social initiatives |

---

## 7. Notifications

| Event | Email Subject | Recipient | Purpose |
|--------|----------------|------------|----------|
| Submission | “We’ve received your vendor application” | Producer | Confirms submission |
| Review Started | “Your application is under review” | Producer | Updates progress |
| Approved | “Welcome! You’re now a verified vendor” | Producer | Final approval |
| Rejected | “Update on your vendor application” | Producer | Informs rejection + next steps |
