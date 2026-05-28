# 📋 L'IMAD MVP FUNCTIONAL REQUIREMENTS

## **CATEGORY 1: ACCOUNTS & PAYMENTS**

**Document Version:** 1.0  
**Status:** Ready for Engineering Handoff  
**Date:** May 27, 2026  
**Total MVP Effort:** 960 hours

---

## 📖 OVERVIEW

This document details **functional requirements** for all MVP features in Category 1: Accounts & Payments. Each feature includes:
- **User Stories** (from multiple perspectives)
- **Acceptance Criteria** (testable, measurable)
- **Functional Flows** (step-by-step interactions)
- **Data Models** (required fields, structure)
- **API Specifications** (if applicable)
- **Technical Requirements** (integrations, dependencies)
- **Success Metrics** (KPIs, monitoring)

---

## 🎯 CATEGORY GOALS

- ✅ Enable customers to hold, access, and transfer money seamlessly
- ✅ Provide Sharia-compliant deposit products (DDA, Call, Time)
- ✅ Support peer-to-peer transfers with <30 sec execution
- ✅ Enable domestic bill payments (50+ billers)
- ✅ Deliver superior account management UX
- ✅ Achieve <5 min complete onboarding to first transaction

---

## 📌 MVP FEATURES BY GROUP

### **Group 1: Digital KYC (1.0) — 120 hours**
- KYC Video Selfie
- ID Scan & OCR
- Address Verification
- Income Verification
- Sharia Preference

### **Group 2: Account Opening (1.1) — 190 hours**
- Account Type Selection
- Demand Deposit Account
- Call Deposit Account
- Time Deposit
- Welcome Flow
- Account Funding

### **Group 3: P2P Transfers (1.2) — 140 hours**
- P2P by Phone/Email
- Request Payment
- Recurring P2P
- P2P History

### **Group 4: Domestic Transfers (1.3) — 240 hours**
- Interbank Transfer (UAEDH)
- Bill Pay (50+ billers)

### **Group 5: Cheque Management (1.4) — 80 hours** (Wave 2A, included for reference)

### **Group 6: Account Management (1.5) — 190 hours**
- Dashboard
- Account Overview
- Transaction History
- Profile Management
- Security Settings
- Notification Preferences

**TOTAL MVP: 780 hours (excluding Wave 2A features)**

---

# 🔑 FEATURE 1.0: DIGITAL KYC (KNOW YOUR CUSTOMER)

## **1.0.1: KYC Video Selfie**

### **User Story**
As a **new customer**, I want to **verify my identity by taking a video selfie**, so that **I can quickly complete KYC without visiting a branch**.

### **Acceptance Criteria**
- ✅ Video recording captures face for 5-10 seconds
- ✅ Facial recognition completes within 5 minutes
- ✅ Auto-approval rate >95% for valid documents
- ✅ Rejection triggers escalation to manual review within 24 hours
- ✅ User receives clear instructions before recording
- ✅ Video is deleted after processing (not stored long-term)
- ✅ Camera permission requested gracefully if denied

### **Functional Flow**

```
User Opens App
    ↓
"Verify Your Identity" Screen
    ↓
[Instructions]
  • "Face must be visible"
  • "Ensure good lighting"
  • "Record 5-10 second video"
    ↓
[Camera Permission]
  • Request permission if not granted
  • Show "Continue" button once permission given
    ↓
[Video Recording]
  • Show live video preview with face detection
  • "Recording..." indicator (count down 5-10 sec)
  • Auto-stop at 10 seconds or manual stop
    ↓
[Processing]
  • "Verifying your identity..." (spinner)
  • In background: Call facial recognition API
    ↓
[Result: <5 min]
  • If APPROVED (95%+):
    → "Identity Verified! ✓"
    → Proceed to next KYC step
  • If REJECTED:
    → "Unable to verify. Please contact support."
    → Show support link
    → Escalate to manual review
```

### **Data Model**

```json
{
  "kyc_selfie": {
    "id": "uuid",
    "customer_id": "uuid",
    "video_file_id": "blob_storage_path",
    "status": "pending|approved|rejected|manual_review",
    "facial_recognition_score": 0.95,
    "ml_confidence": 0.97,
    "timestamp_captured": "2026-03-20T10:30:00Z",
    "timestamp_processed": "2026-03-20T10:32:45Z",
    "processing_time_seconds": 165,
    "reviewer_id": "uuid (if manual)",
    "reviewer_notes": "string (if manual)",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /kyc/video-selfie/start**
Request facial recognition processing

```json
{
  "customer_id": "uuid",
  "video_file_id": "blob_storage_path",
  "video_size_mb": 15,
  "duration_seconds": 8
}
```

Response:
```json
{
  "kyc_selfie_id": "uuid",
  "status": "processing",
  "estimated_completion_seconds": 120
}
```

#### **GET /kyc/video-selfie/{id}/status**
Check verification status

```json
{
  "status": "processing|approved|rejected|manual_review",
  "confidence_score": 0.95,
  "result": {
    "face_detected": true,
    "lighting_adequate": true,
    "face_quality": "excellent",
    "match_score": 0.98
  }
}
```

### **Technical Requirements**

- **Integrations:**
  - Facial recognition API (AWS Rekognition, Azure Face API, or Clarifai)
  - Video blob storage (AWS S3, Azure Blob)
  - Background job queue (for async processing)
  
- **Performance:**
  - <5 min processing time (SLA 95%)
  - <2 sec video upload completion
  - Auto-delete video after 30 days retention
  
- **Security:**
  - AES-256 encryption for video in transit and at rest
  - Face recognition score must be >0.90 for auto-approval
  - Manual review queue for borderline cases (0.70-0.90 confidence)
  - Audit log all facial recognition queries
  
- **Error Handling:**
  - Network timeout: Retry 3x, then manual review
  - Poor lighting: Reject with clear message to re-record
  - Face not detected: Reject immediately with instructions
  - AI service unavailable: Queue for manual review

### **Success Metrics**

- Auto-approval rate: 95%+
- Processing time P50: <2 min
- Processing time P95: <5 min
- User completion rate: 85%+ (don't abandon)
- Escalation rate to manual review: <5%

---

## **1.0.2: ID Scan & OCR**

### **User Story**
As a **new customer**, I want to **upload my UAE ID or passport and have the data auto-populated**, so that **I don't have to manually type everything**.

### **Acceptance Criteria**
- ✅ Supports UAE ID (front + back) and passport
- ✅ OCR accuracy >98% on key fields (name, DOB, ID number)
- ✅ Auto-extract: ID number, full name, nationality, DOB, expiry date
- ✅ Manual override available for any extracted field
- ✅ User can re-upload if image quality poor
- ✅ Front & back captured separately (2 photos)
- ✅ Document expiry validated (reject if expired >30 days)

### **Functional Flow**

```
"Upload Your ID" Screen
    ↓
[Choose Document Type]
  • UAE ID (front)
  • UAE ID (back)
  • Passport
  • Driver's License
    ↓
[Capture Photo]
  • Option 1: Take photo (camera)
  • Option 2: Upload file (gallery)
    ↓
[OCR Processing]
  • "Processing document..."
  • Call OCR API
  • Extract key fields
    ↓
[Manual Review Screen]
  Show extracted data:
  ┌─────────────────────┐
  │ ID Number: [______] │ ← Editable
  │ Full Name: [______] │ ← Editable
  │ DOB: [______]       │ ← Editable
  │ Nationality: [____] │ ← Editable
  │ Expiry: [______]    │ ← Editable
  │ [Edit] [Confirm]    │
  └─────────────────────┘
    ↓
[Validation]
  • Check expiry not expired >30 days
  • Verify ID number format for UAE IDs
  • If any issues → Show error, allow re-upload
    ↓
[Success]
  → "Document verified ✓"
  → Move to next KYC step
```

### **Data Model**

```json
{
  "id_document": {
    "id": "uuid",
    "customer_id": "uuid",
    "document_type": "uae_id|passport|drivers_license",
    "document_side": "front|back",
    "image_file_id": "blob_storage_path",
    "ocr_raw_text": "string",
    "extracted_fields": {
      "id_number": "123456789",
      "full_name": "Ahmed Mohammed Al Mansouri",
      "nationality": "United Arab Emirates",
      "date_of_birth": "1990-05-15",
      "gender": "M",
      "expiry_date": "2028-03-12",
      "issue_date": "2018-03-12"
    },
    "ocr_confidence": {
      "id_number": 0.99,
      "full_name": 0.98,
      "dob": 0.97,
      "expiry": 0.99
    },
    "manual_corrections": {
      "full_name": "Original: 'Ahmed Mohd Al Mansouri', Corrected: 'Ahmed Mohammed Al Mansouri'",
      "corrected_by": "customer|admin"
    },
    "validation_status": "valid|expired|poor_quality|rejected",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /kyc/id-document/extract**
Extract data from ID document via OCR

```json
{
  "customer_id": "uuid",
  "document_type": "uae_id",
  "image_file_id": "blob_storage_path",
  "document_side": "front"
}
```

Response:
```json
{
  "extraction_id": "uuid",
  "status": "success|poor_quality|unreadable",
  "extracted_fields": {
    "id_number": "123456789",
    "full_name": "Ahmed Mohammed Al Mansouri",
    "date_of_birth": "1990-05-15",
    "expiry_date": "2028-03-12"
  },
  "confidence_scores": {
    "id_number": 0.99,
    "full_name": 0.98,
    "date_of_birth": 0.97,
    "expiry_date": 0.99
  },
  "warnings": [
    "Image quality could be improved - some edges cut off",
    "Document expiry date approaching (expires in 6 months)"
  ]
}
```

#### **PUT /kyc/id-document/{id}/verify**
User confirms or corrects extracted data

```json
{
  "extracted_fields": {
    "id_number": "123456789",
    "full_name": "Ahmed Mohammed Al Mansouri",
    "date_of_birth": "1990-05-15",
    "nationality": "United Arab Emirates"
  },
  "corrections": {
    "full_name": "User noticed OCR typo and corrected it"
  }
}
```

### **Technical Requirements**

- **Integrations:**
  - OCR API (Tesseract, AWS Textract, Azure Computer Vision)
  - UAE ID database validation (via GDRP/Emirates ID authority if available)
  - Image storage (AWS S3)
  
- **Performance:**
  - OCR processing <30 seconds
  - Support documents up to 10 MB
  - Auto-resize large images to <2 MB
  
- **Security:**
  - Encrypt document images at rest (AES-256)
  - Delete images after 90 days (compliance requirement)
  - Audit log all OCR operations
  - No storing of extracted PII in logs
  
- **Validation:**
  - UAE ID format: 123456789 (9 digits)
  - Passport: Valid format per country
  - DOB: Must be >18 years old
  - Expiry: Reject if expired >30 days ago

### **Success Metrics**

- OCR accuracy: 98%+ on critical fields
- Processing time: <30 sec P95
- User satisfaction: 85%+ (correct extraction on first try)
- Manual correction rate: <5% (indicates good OCR quality)

---

## **1.0.3: Address Verification**

### **User Story**
As a **compliance team**, I want to **automatically verify customer address against government databases**, so that **we ensure KYC compliance with UAE regulations**.

### **Acceptance Criteria**
- ✅ Verify address in real-time against UAE municipality/postal database
- ✅ Accept address if match confidence >90%
- ✅ Flag for manual review if 70-90% confidence
- �� Reject if no match found
- ✅ Support Dubai, Abu Dhabi, Sharjah addresses (and other emirates)
- ✅ Handle address variations (abbreviations, alternative names)
- ✅ Complete within 10 seconds

### **Functional Flow**

```
[Address from ID Document or User Input]
  ↓
[Parse Address Components]
  • Building number
  • Street name
  • Area/District
  • Emirate
  • Postal code (if provided)
  ↓
[Query Government Database]
  • Call UAE address verification service
  • Send normalized address components
  ↓
[Match Results: <10 sec]
  • Confidence: >90% → Auto-approve ✓
  • Confidence: 70-90% → Flag for manual review ⚠
  • Confidence: <70% → Reject ✗
  ↓
[User Communication]
  • If approved: "Address verified ✓"
  • If flagged: "Address verification pending - we'll follow up within 24 hours"
  • If rejected: "Address could not be verified. Please provide alternative."
```

### **Data Model**

```json
{
  "address_verification": {
    "id": "uuid",
    "customer_id": "uuid",
    "input_address": {
      "building_number": "123",
      "street_name": "Sheikh Zayed Road",
      "area": "Downtown Dubai",
      "emirate": "Dubai",
      "postal_code": "12345"
    },
    "normalized_address": "123 Sheikh Zayed Road, Downtown Dubai, Dubai 12345, UAE",
    "verification_service": "DubaiMunicipality|AbuDhabiMunicipality|...",
    "match_confidence": 0.95,
    "verified_address": "123 Sheikh Zayed Road, Downtown Dubai, Dubai 12345, UAE",
    "status": "verified|manual_review|rejected",
    "timestamp_verified": "2026-03-20T10:35:00Z",
    "manual_review_id": "uuid (if applicable)",
    "created_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /kyc/address/verify**
Verify address against government database

```json
{
  "customer_id": "uuid",
  "address": {
    "building_number": "123",
    "street_name": "Sheikh Zayed Road",
    "area": "Downtown Dubai",
    "emirate": "Dubai",
    "postal_code": "12345"
  }
}
```

Response:
```json
{
  "verification_id": "uuid",
  "status": "verified|manual_review|rejected",
  "match_confidence": 0.95,
  "verified_address": "123 Sheikh Zayed Road, Downtown Dubai, Dubai 12345, UAE",
  "processing_time_ms": 2340,
  "notes": "Exact match found in Dubai Municipality records"
}
```

### **Technical Requirements**

- **Integrations:**
  - UAE address verification service (Dubai Municipality, DEWA, etc.)
  - Google Maps API for address normalization
  - Fallback: Manual verification if service unavailable
  
- **Performance:**
  - <10 sec response time
  - 99.5% uptime (use fallback if service down)
  
- **Security:**
  - Don't log PII in transaction logs
  - Audit all address verifications
  - Rate limit to 100 requests/min per customer
  
- **Accuracy:**
  - Support address variations (Sheikh Zayed Rd vs. Sheikh Zayed Road)
  - Handle Emirates abbreviations (DXB vs. Dubai)
  - Accept alternative postal codes if building ambiguous

### **Success Metrics**

- Verification success rate: 95%+
- Processing time P95: <5 sec
- Manual review escalation: <5%
- False positive rate: <1%

---

## **1.0.4: Income Verification**

### **User Story**
As a **credit risk team**, I want to **verify customer income via salary account link or document upload**, so that **we assess credit worthiness for lending products**.

### **Acceptance Criteria**
- ✅ Support linking salary account (auto-verify salary deposits)
- ✅ Support document upload (payslips, bank statements, employment letter)
- ✅ Support 10+ bank formats (FAB, ADIB, Mashreq, etc.)
- ✅ Verify last 3 months of salary deposits
- ✅ Calculate average monthly salary
- ✅ Flag discrepancies (salary gaps, unusual patterns)
- ✅ Complete income verification within 24 hours
- ✅ Support self-employed (tax returns, invoices)

### **Functional Flow**

```
"Verify Your Income" Screen
    ↓
[Choose Verification Method]
  • Link salary account
  • Upload payslips (3 months)
  • Upload bank statements (3 months)
  • Employment letter + documents
    ↓
[Path 1: Link Salary Account]
  • Ask for employer bank details
  • "Which bank? [FAB ▼]"
  • Authenticate with employer account
  • Auto-pull last 3 salary deposits
  • Verify regular pattern
    ↓
[Path 2: Upload Documents]
  • "Upload payslips for last 3 months"
  • Multiple file upload
  • OCR extract salary info
  • Manual review if discrepancies
    ↓
[Processing]
  • Calculate average monthly salary
  • Verify employment dates align
  • Flag if salary drops >20% month-to-month
  • Calculate debt-to-income ratio
    ↓
[Result: Within 24 hours]
  • "Income verified: AED 15,000/month"
  • Show breakdown: salary, deductions, net
  • Ready for lending products ✓
```

### **Data Model**

```json
{
  "income_verification": {
    "id": "uuid",
    "customer_id": "uuid",
    "verification_method": "linked_salary|document_upload|self_employed",
    "verification_status": "pending|verified|rejected|needs_review",
    "income_details": {
      "average_monthly_salary_aed": 15000,
      "salary_frequency": "monthly",
      "last_3_months": [
        {
          "month": "2026-01",
          "salary_received": 15000,
          "date_received": "2026-01-05"
        },
        {
          "month": "2026-02",
          "salary_received": 15000,
          "date_received": "2026-02-05"
        },
        {
          "month": "2026-03",
          "salary_received": 15000,
          "date_received": "2026-03-05"
        }
      ],
      "employment_status": "employed|self_employed|retired",
      "employer_name": "ABC Company LLC",
      "employment_start_date": "2015-06-01",
      "occupation": "Software Engineer"
    },
    "source_bank": "FAB",
    "source_account_last4": "1234",
    "documents_uploaded": [
      "payslip_jan2026.pdf",
      "payslip_feb2026.pdf",
      "payslip_mar2026.pdf"
    ],
    "anomalies_detected": [],
    "verified_at": "2026-03-20T15:45:00Z",
    "verified_by": "automated|manual_review",
    "created_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /kyc/income/verify**
Submit income for verification

```json
{
  "customer_id": "uuid",
  "verification_method": "linked_salary|document_upload",
  "salary_account": {
    "bank": "FAB",
    "account_number": "1234567890",
    "account_holder_name": "Ahmed Mohammed"
  },
  "documents": [
    {
      "type": "payslip",
      "file_id": "uuid",
      "month": "2026-03"
    }
  ]
}
```

Response:
```json
{
  "income_verification_id": "uuid",
  "status": "pending|verified|rejected",
  "average_monthly_income": 15000,
  "verification_summary": {
    "last_3_months_salary": [15000, 15000, 15000],
    "salary_regularity": "consistent",
    "employment_confirmed": true
  },
  "next_steps": "You're approved for lending products!"
}
```

#### **GET /kyc/income/{id}/status**
Check verification status

```json
{
  "status": "pending|verified|rejected",
  "verified_income_aed": 15000,
  "documents_reviewed": 3,
  "timeline": "Typically reviewed within 24 hours"
}
```

### **Technical Requirements**

- **Integrations:**
  - Bank APIs for salary account linking (FAB, ADIB, Mashreq, DIB, etc.)
  - Document OCR for payslip parsing
  - Employment verification service (if available)
  
- **Performance:**
  - Linked salary: Real-time verification
  - Document upload: <24 hour review time
  
- **Security:**
  - PCI DSS compliance for bank account linking
  - OAuth 2.0 for secure bank authentication
  - Don't store salary account credentials
  - Audit log all income verifications
  
- **Validation Rules:**
  - Monthly salary >AED 1,000 (minimum)
  - Salary consistency: Allow ±10% variance month-to-month
  - Employment dates: Must be >6 months current role
  - Self-employed: Tax returns or invoices for 12 months

### **Success Metrics**

- Verification completion rate: 90%+
- Auto-verification rate (linked salary): 85%+
- Average processing time: <4 hours
- False rejection rate: <2%

---

## **1.0.5: Sharia Preference**

### **User Story**
As a **Muslim customer**, I want to **mark my account as Islamic during KYC**, so that **I only see Sharia-compliant products and the app respects Islamic principles**.

### **Acceptance Criteria**
- ✅ Optional toggle during KYC: "This is an Islamic account"
- ✅ If selected, hide all non-Sharia products (interest-bearing accounts, non-halal investments)
- ✅ Show only Islamic products: Murabaha loans, Ijara mortgages, Islamic funds
- ✅ Display Islamic indicators (✓ Sharia-compliant) on all products
- ✅ Enable Islamic UX features (prayer times, Zakat calculator)
- ✅ Allow changing preference later in settings
- ✅ Can choose "Both" (show all, but flag Islamic vs conventional)

### **Functional Flow**

```
[KYC - Near End]
    ↓
"Account Preferences" Screen
  ┌─────────────────────────────────┐
  │ Account Type:                   │
  │ ○ Islamic Account               │
  │   (Sharia-compliant products)   │
  │ ○ Conventional Account          │
  │   (All products)                │
  │ ○ Both                          │
  │   (Show all, flag Islamic)      │
  │                                 │
  │ [Continue]                      │
  └─────────────────────────────────┘
    ↓
[If Islamic Selected]
  → "Great! Your account is now Sharia-compliant"
  → Show: Prayer times, Zakat calculator, Islamic products
    ↓
[If Conventional Selected]
  → Proceed normally (conventional products shown)
    ↓
[If Both Selected]
  → Show all products
  → Flag each with [✓ Islamic] badge
```

### **Data Model**

```json
{
  "account_preferences": {
    "id": "uuid",
    "customer_id": "uuid",
    "account_type": "islamic|conventional|both",
    "sharia_compliant": true,
    "islamic_features_enabled": {
      "prayer_times": true,
      "zakat_calculator": true,
      "islamic_calendar": true,
      "ramadan_mode": true,
      "halal_merchant_filter": true
    },
    "product_visibility": {
      "show_conventional_accounts": false,
      "show_interest_investments": false,
      "show_non_halal_merchants": false,
      "show_islamic_products_only": true
    },
    "communication_preferences": {
      "prayer_time_notifications": true,
      "zakat_reminders": true,
      "ramadan_tips": true,
      "islamic_education_content": true
    },
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /kyc/preferences/sharia**
Set Sharia preference during KYC

```json
{
  "customer_id": "uuid",
  "account_type": "islamic|conventional|both"
}
```

Response:
```json
{
  "account_id": "uuid",
  "account_type": "islamic",
  "preferences_set": true,
  "islamic_features": [
    "prayer_times",
    "zakat_calculator",
    "islamic_calendar",
    "ramadan_mode"
  ]
}
```

#### **PUT /account/{id}/preferences/sharia**
Update Sharia preference anytime

```json
{
  "account_type": "islamic|conventional|both"
}
```

### **Technical Requirements**

- **Data Management:**
  - Flag all products with "Sharia_compliant" boolean
  - Filter product list based on preference
  - Support preference changes mid-flight
  
- **Product Tagging:**
  - Every product must have Sharia_compliant field
  - Sharia Board approval reference for each Islamic product
  - Compliance documentation for audit
  
- **UI/UX:**
  - Show [✓ Islamic] badge on Sharia-compliant products
  - Explain Islamic concepts (Murabaha, Ijara, etc.)
  - Show Sharia Board approval cert on Islamic products
  
- **Integrations:**
  - Prayer times API (Aladhan, MuslimPro)
  - Islamic calendar data source
  - Zakat calculation logic

### **Success Metrics**

- Islamic account adoption rate: 60%+
- Islamic feature activation rate: 75%+
- Islamic product adoption (of Islamic accounts): 40%+
- User satisfaction: 90%+ (Islamic account users)

---

## ✅ GROUP 1 (KYC) SUMMARY

| Feature | Hours | Status | Dependencies |
|---------|-------|--------|--------------|
| KYC Video Selfie | 40 | ✅ MVP | Facial recognition API |
| ID Scan & OCR | 30 | ✅ MVP | OCR API, ID validation |
| Address Verification | 20 | ✅ MVP | UAE address API |
| Income Verification | 20 | ✅ MVP | Bank APIs, OCR |
| Sharia Preference | 10 | ✅ MVP | Product catalog tagging |
| **GROUP 1 TOTAL** | **120** | ✅ | Ready for engineering |

---

**[Continuing with ACCOUNT OPENING (1.1), P2P TRANSFERS (1.2), DOMESTIC TRANSFERS (1.3), AND ACCOUNT MANAGEMENT (1.5) in next sections...]**

---

**Status:** ✅ **SECTION COMPLETE - Ready for Engineering Handoff**

**Next:** Account Opening (1.1) → P2P Transfers (1.2) → Domestic Transfers (1.3) → Account Management (1.5)