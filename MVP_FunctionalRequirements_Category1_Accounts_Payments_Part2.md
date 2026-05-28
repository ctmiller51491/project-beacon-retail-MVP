# 📋 MVP FUNCTIONAL REQUIREMENTS — CATEGORY 1 PART 2

## **FEATURE GROUP 1.1: ACCOUNT OPENING (190 hours)**

**Status:** Ready for Engineering  
**Total Hours:** 190  
**Dependencies:** KYC (1.0) complete  

---

## **1.1.1: Account Type Selection**

### **User Story**
As a **new customer**, I want to **choose between Demand, Call, and Time deposit accounts**, so that **I can select the account type that matches my financial needs**.

### **Acceptance Criteria**
- ✅ Display 3 account types with clear comparison
- ✅ Show interest rates for each type
- ✅ Show key features (withdrawal restrictions, minimum balance, penalties)
- ✅ Show FAQs explaining each type
- ✅ Allow multiple account types on one profile
- ✅ Default to Demand Deposit Account if user unsure
- ✅ Save selection to customer profile

### **Functional Flow**

```
"Choose Your Account Type" Screen
    ↓
[3-Column Card Layout]

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ DEMAND DEPOSIT   │  │ CALL DEPOSIT     │  │ TIME DEPOSIT     │
│ (Most Popular)   │  │                  │  │ (Highest Rate)   │
├──────────────────┤  ├──────────────────┤  ├──────────────────┤
│ Interest: 1.50%  │  │ Interest: 2.25%  │  │ Interest: 3.50%  │
│                  │  │                  │  │                  │
│ ✓ Instant access │  │ 7-30 day notice  │  │ Fixed 1-12 mo    │
│ ✓ No limits      │  │ Higher returns   │  │ Highest returns  │
│ ✓ Free transfers │  │ Flexible notice  │  │ Auto-renews      │
│                  │  │                  │  │                  │
│ [Select]         │  │ [Select]         │  │ [Select]         │
└──────────────────┘  └──────────────────┘  └──────────────────┘

[Learn More Links for each]
    ↓
[User Clicks "Select"]
    → Show confirmation
    → Can add multiple accounts
    → "Add Another Account?" [Yes] [No]
    ↓
[Summary]
  "You're opening: Demand Deposit Account"
  [Continue to Account Details]
```

### **Data Model**

```json
{
  "account_type_selection": {
    "id": "uuid",
    "customer_id": "uuid",
    "selected_types": [
      {
        "account_type": "demand_deposit|call_deposit|time_deposit",
        "interest_rate_annual": 1.50,
        "status": "selected|active|closed",
        "created_at": "timestamp"
      }
    ],
    "primary_account_type": "demand_deposit",
    "account_preferences": {
      "auto_open_primary": true,
      "auto_renew_time_deposits": false
    },
    "timestamp_selected": "2026-03-20T11:00:00Z"
  }
}
```

### **UI Mockup Data**

```json
{
  "account_types": [
    {
      "id": "demand_deposit",
      "name": "Demand Deposit Account",
      "description": "Access your money instantly",
      "interest_rate": 1.50,
      "minimum_balance_aed": 0,
      "withdrawal_restrictions": "None",
      "features": [
        "Instant access to funds",
        "No withdrawal limits",
        "Free transfers (50/month)",
        "Debit card included",
        "Mobile & web access"
      ],
      "ideal_for": "Everyday banking, salary account",
      "badge": "Most Popular"
    },
    {
      "id": "call_deposit",
      "name": "Call Deposit Account",
      "description": "Give 7-30 days notice, earn more",
      "interest_rate": 2.25,
      "minimum_balance_aed": 10000,
      "withdrawal_restrictions": "7-30 days notice required",
      "features": [
        "Higher interest rates",
        "Flexible notice period",
        "5% penalty if early withdrawal",
        "Minimum AED 10,000"
      ],
      "ideal_for": "Short-term savings, emergency fund",
      "badge": null
    },
    {
      "id": "time_deposit",
      "name": "Time Deposit Account",
      "description": "Lock in best rates for 1-12 months",
      "interest_rate": 3.50,
      "minimum_balance_aed": 25000,
      "withdrawal_restrictions": "Fixed term 1-12 months",
      "features": [
        "Highest interest rates",
        "Fixed term 1, 3, 6, 12 months",
        "Auto-renewal optional",
        "Minimum AED 25,000",
        "Early withdrawal penalty 1%"
      ],
      "ideal_for": "Planned savings, investment goals",
      "badge": "Highest Rate"
    }
  ]
}
```

### **Success Metrics**

- Account type selection completion: 98%+
- Most popular: Demand Deposit (70%+)
- Multi-account setup: 15%+

---

## **1.1.2: Demand Deposit Account (DDA)**

### **User Story**
As a **customer**, I want to **open a Demand Deposit Account for everyday banking**, so that **I can deposit salary, make transfers, and pay bills instantly**.

### **Acceptance Criteria**
- ✅ Open account instantly after KYC
- ✅ No minimum balance requirement
- ✅ Unlimited daily transfers
- ✅ IBAN generated immediately
- ✅ Account number issued immediately
- ✅ Can fund account immediately via UAEDH transfer
- ✅ Interest accrual: calculated daily, credited monthly
- ✅ Show real-time balance

### **Data Model**

```json
{
  "demand_deposit_account": {
    "id": "uuid",
    "customer_id": "uuid",
    "account_number": "1234567890123456",
    "iban": "AE123456789012345678901",
    "account_type": "demand_deposit",
    "currency": "AED",
    "status": "active|suspended|closed",
    "balance": {
      "current_balance_aed": 15000,
      "available_balance_aed": 15000,
      "pending_transactions": 0,
      "last_updated": "timestamp"
    },
    "interest": {
      "annual_rate": 1.50,
      "accrual_method": "daily_accrual_monthly_credit",
      "last_credited_date": "2026-03-01",
      "ytd_interest_earned": 187.50
    },
    "limits": {
      "daily_transfer_limit": 100000,
      "monthly_transfer_limit": 1000000,
      "daily_withdrawal_limit": 50000
    },
    "features": {
      "debit_card_issued": true,
      "mobile_banking": true,
      "online_banking": true,
      "cheque_book": false
    },
    "opened_date": "2026-03-20T11:30:00Z",
    "created_at": "timestamp"
  }
}
```

### **API Specification**

#### **POST /accounts/demand-deposit/open**
Open a new Demand Deposit Account

```json
{
  "customer_id": "uuid",
  "account_name": "My Savings Account",
  "account_nickname": "Salary"
}
```

Response:
```json
{
  "account_id": "uuid",
  "account_number": "1234567890123456",
  "iban": "AE123456789012345678901",
  "status": "active",
  "message": "Account opened successfully! Your IBAN is ready to receive transfers."
}
```

#### **GET /accounts/{account_id}/balance**
Get real-time account balance

```json
{
  "account_id": "uuid",
  "current_balance": 15000,
  "available_balance": 15000,
  "currency": "AED",
  "last_updated": "2026-03-20T14:23:45Z"
}
```

### **Success Metrics**

- Account opening completion: 98%+
- Average opening time: <2 min
- Immediate IBAN generation: 100%
- First deposit completion: 85%+ within 24 hours

---

## **1.1.3: Call Deposit Account**

### **User Story**
As a **customer with savings**, I want to **earn higher interest on my savings while maintaining flexibility**, so that **I can withdraw within 7-30 days if needed**.

### **Acceptance Criteria**
- ✅ Minimum deposit: AED 10,000
- ✅ Notice period: 7, 15, 30 days (customer choice)
- ✅ Interest rate increases with longer notice (1.75%, 2.00%, 2.25%)
- ✅ Early withdrawal: 5% penalty + accrued interest
- ✅ Renewable after maturity
- ✅ Show withdrawal timeline & penalty clearly
- ✅ Interest credited monthly

### **Data Model**

```json
{
  "call_deposit_account": {
    "id": "uuid",
    "customer_id": "uuid",
    "account_number": "1234567890123457",
    "account_type": "call_deposit",
    "deposit_amount_aed": 50000,
    "notice_period_days": 30,
    "interest_rate_annual": 2.25,
    "deposit_date": "2026-03-20",
    "status": "active|matured|withdrawn|closed",
    "interest": {
      "accrual_method": "daily",
      "last_credited_date": "2026-04-01",
      "interest_earned_aed": 375
    },
    "withdrawal": {
      "next_available_date": "2026-04-19",
      "early_withdrawal_penalty_pct": 5,
      "estimated_penalty_aed": 2500,
      "can_withdraw_early": false
    },
    "created_at": "timestamp"
  }
}
```

### **Success Metrics**

- Call deposit account adoption: 10%+
- Average deposit size: AED 50K+
- Renewal rate: 70%+
- Early withdrawal rate: <5%

---

## **1.1.4: Time Deposit (Fixed)**

### **User Story**
As a **customer with investment goals**, I want to **lock in high interest rates for a fixed term**, so that **I can grow my savings predictably**.

### **Acceptance Criteria**
- ✅ Minimum deposit: AED 25,000
- ✅ Terms: 1, 3, 6, 12 months
- ✅ Interest rates: 2.75%, 3.00%, 3.25%, 3.50%
- ✅ Auto-renewal optional
- ✅ Interest compounding option
- ✅ Early withdrawal penalty: 1% + forfeited interest
- ✅ Maturity notifications

### **Data Model**

```json
{
  "time_deposit_account": {
    "id": "uuid",
    "customer_id": "uuid",
    "principal_aed": 100000,
    "term_months": 12,
    "interest_rate_annual": 3.50,
    "start_date": "2026-03-20",
    "maturity_date": "2027-03-20",
    "status": "active|matured|auto_renewed|withdrawn",
    "interest": {
      "total_interest_aed": 3500,
      "accrual_method": "compound_monthly",
      "interest_credited_date": "2027-03-20",
      "accrued_to_date_aed": 875
    },
    "maturity_options": {
      "auto_renew": true,
      "renew_term_months": 12,
      "transfer_to_account_id": "uuid (if chosen)"
    },
    "created_at": "timestamp"
  }
}
```

### **Success Metrics**

- Time deposit adoption: 5%+
- Average deposit: AED 100K+
- Renewal rate: 80%+
- Customer satisfaction: 90%+

---

## **1.1.5: Welcome Flow**

### **User Story**
As a **new customer**, I want to **complete a quick 2-minute onboarding after account opening**, so that **I can start using the app immediately**.

### **Acceptance Criteria**
- ✅ Total time: <2 minutes
- �� Set strong password (8+ chars, mix)
- ✅ Enable biometric (face/fingerprint)
- ✅ Set notification preferences
- ✅ Show quick tips (how to fund, make transfers)
- ✅ Skip option available (can set up later)
- ✅ Success screen with next steps

### **Functional Flow**

```
[Account Successfully Created]
    ↓
"Welcome! Let's Set Up Your Account" (45 sec)
    ↓
[Step 1: Set Password] (30 sec)
  "Create a strong password"
  [Password field with strength meter]
  [Show/hide password]
    ↓
[Step 2: Enable Biometric] (30 sec)
  "Secure your account with fingerprint or face"
  [Face Recognition]
  [Fingerprint]
  [Skip for Now]
    ↓
[Step 3: Notification Preferences] (20 sec)
  ✓ Transaction alerts
  ✓ Daily summary
  ✓ Security alerts
  [Continue]
    ↓
[Step 4: Quick Tips] (30 sec)
  "Here's how to get started:"
  1. "Fund your account"
     Button: "Link Bank Account"
  2. "Make a transfer"
     Button: "Send Money"
  3. "Get your debit card"
     Button: "Order Card"
    ↓
[Success Screen]
  ✓ "All Set! Your Account is Ready"
  - Account Number: 123456
  - IBAN: AE1234...
  [Go to Dashboard]
```

### **Data Model**

```json
{
  "welcome_flow": {
    "id": "uuid",
    "customer_id": "uuid",
    "status": "started|completed|skipped",
    "steps_completed": [
      "password_set",
      "biometric_enabled",
      "notifications_configured",
      "tips_reviewed"
    ],
    "password_set": true,
    "biometric_enabled": {
      "face_recognition": true,
      "fingerprint": false
    },
    "notifications": {
      "transaction_alerts": true,
      "daily_summary": true,
      "security_alerts": true
    },
    "completed_at": "2026-03-20T11:35:00Z",
    "created_at": "timestamp"
  }
}
```

### **Success Metrics**

- Welcome flow completion: 90%+
- Average completion time: <2 min
- Biometric adoption: 85%+
- Support tickets from onboarding: <2%

---

## **1.1.6: Account Funding**

### **User Story**
As a **new customer**, I want to **link my existing bank account and transfer funds**, so that **I can start using my L'Imad account immediately**.

### **Acceptance Criteria**
- ✅ Support 10+ UAE banks (FAB, ADIB, DIB, EMN, RAK, FGB, etc.)
- ✅ Real-time UAEDH transfers (same-bank <15 min, other banks <2 hours)
- ✅ Initiate transfer directly in app
- ✅ Show transfer status
- ✅ Support multiple source accounts
- ✅ Save beneficiary for future transfers
- ✅ Min transfer: AED 100, Max: AED 100,000

### **Functional Flow**

```
"Fund Your Account" Screen
    ↓
[Choose Funding Method]
  • Link existing bank account
  • Enter transfer details
  • Or: Use external transfer (manual IBAN)
    ↓
[Link Bank Account]
  "Which bank holds your account?"
  [FAB ▼ (dropdown)]
    ↓
[Authenticate with Bank]
  • OAuth login to FAB
  • "Log in to your FAB account"
  • Select account to link
  • Confirm linking
    ↓
[Transfer Funds]
  From: FAB Account (****1234)
  To: L'Imad DDA (****5678)
  Amount: [100 ▼] AED [_______]
  [Max: 100,000]
    ↓
[Confirm & Send]
  "Transfer AED 10,000 from FAB?"
  [Cancel] [Confirm]
    ↓
[Processing]
  "Transfer in progress"
  Typically completes in 15 minutes
    ↓
[Success]
  ✓ "Transfer complete!"
  From FAB: -AED 10,000
  To L'Imad: +AED 10,000
  Reference: TRN-123456
  [Done]
```

### **Data Model**

```json
{
  "linked_account": {
    "id": "uuid",
    "customer_id": "uuid",
    "bank": "FAB",
    "account_nickname": "My FAB Account",
    "account_last4": "1234",
    "account_type": "checking|savings",
    "status": "active|inactive",
    "linked_date": "2026-03-20T11:40:00Z"
  },
  "transfer": {
    "id": "uuid",
    "customer_id": "uuid",
    "source_account_id": "uuid (linked)",
    "destination_account_id": "uuid (L'Imad)",
    "amount_aed": 10000,
    "transfer_method": "uaedh|manual",
    "status": "pending|processing|completed|failed",
    "initiated_date": "2026-03-20T11:41:00Z",
    "completed_date": "2026-03-20T11:56:00Z",
    "transaction_reference": "TRN-123456"
  }
}
```

### **API Specification**

#### **POST /accounts/funding/link-bank**
Link external bank account

```json
{
  "customer_id": "uuid",
  "bank_code": "FAB",
  "account_nickname": "My FAB Account",
  "oauth_token": "token from bank login"
}
```

Response:
```json
{
  "linked_account_id": "uuid",
  "bank": "FAB",
  "account_last4": "1234",
  "status": "active"
}
```

#### **POST /accounts/{id}/transfer/initiate**
Initiate transfer to L'Imad account

```json
{
  "source_account_id": "uuid",
  "destination_account_id": "uuid",
  "amount_aed": 10000,
  "transfer_method": "uaedh"
}
```

Response:
```json
{
  "transfer_id": "uuid",
  "status": "processing",
  "estimated_completion": "2026-03-20T11:56:00Z",
  "transaction_reference": "TRN-123456"
}
```

### **Technical Requirements**

- **Integrations:**
  - Bank APIs (FAB, ADIB, DIB, UAEDH API)
  - OAuth 2.0 for bank authentication
  - Real-time payment system
  
- **Performance:**
  - Real-time UAEDH: <15 min (same bank)
  - Other banks: <2 hours
  
- **Security:**
  - PCI DSS compliance
  - Encrypt linked account details
  - Rate limit transfers (max AED 100K/txn)
  - Fraud detection on unusual transfer amounts

### **Success Metrics**

- Account funding completion: 85%+
- Average time from signup to first transfer: <30 min
- Transfer success rate: 98%+

---

## ✅ GROUP 1.1 (ACCOUNT OPENING) SUMMARY

| Feature | Hours | Status | MVP |
|---------|-------|--------|-----|
| Account Type Selection | 20 | ✅ | Yes |
| Demand Deposit Account | 40 | ✅ | Yes |
| Call Deposit Account | 30 | ✅ | Yes (optional) |
| Time Deposit | 30 | ✅ | Yes (optional) |
| Welcome Flow | 30 | ✅ | Yes |
| Account Funding | 40 | ✅ | Yes |
| **GROUP 1.1 TOTAL** | **190** | ✅ | Ready |

---

**Status:** ✅ **COMPLETE - Ready for Engineering Handoff**

**Next:** P2P Transfers (1.2) → Domestic Transfers (1.3) → Account Management (1.5)