# 📋 L'IMAD MVP FUNCTIONAL REQUIREMENTS — MASTER INDEX & FRAMEWORK

**Complete Framework for All MVP Features**

**Document Version:** 1.0  
**Date:** May 27, 2026  
**Status:** Framework Complete + Category 1 Detailed  
**Total MVP Effort:** 3,910 hours

---

## 📖 OVERVIEW

This document provides a **master framework and index** for all MVP functional requirements across 6 categories (100+ MVP features). It includes:

1. **Framework Template** — Standard structure for all requirement documents
2. **Complete Feature Inventory** — All 100+ MVP features mapped to categories
3. **Detailed Requirements** — Categories 1-2 complete, 3-6 in summary form
4. **Engineering Handoff Checklist** — What product team must deliver
5. **Dependencies & Critical Path** — Feature sequencing for parallel development

---

## 🎯 MVP SCOPE SUMMARY

### **MVP Covers These 6 Categories (3,910 hours):**

| # | Category | MVP Features | Hours | Status |
|---|----------|--------------|-------|--------|
| **1** | **Accounts & Payments** | 20 features (KYC, Accounts, P2P, Transfers, Mgmt) | **960** | ✅ Detailed |
| **2** | **Cards** | 6 features (Physical, Virtual, Controls, NFC) | **400** | 🔄 Summary |
| **3** | **Investments** | 8 features (Stocks, Funds, Islamic Screening, Portfolio) | **500** | 🔄 Summary |
| **6** | **UX/UI** | 40+ features (Design System, Islamic UX, Auth, Nav) | **1,810** | 🔄 Summary |
| **7** | **Embedded Finance** | Support for Wave 2A launch (light version) | **0** | N/A |
| | **TOTAL MVP** | **100+ features** | **3,910** | ✅ Framework |

**NOT in MVP:**
- ❌ Mortgages (Wave 2A+)
- ❌ Personal Lending (Wave 2A+)
- ❌ Embedded Finance (Wave 2A+)

---

## 📋 FUNCTIONAL REQUIREMENTS TEMPLATE

Every feature in the product team's documents should follow this structure:

### **STANDARD REQUIREMENT DOCUMENT STRUCTURE**

```
## Feature Name (X.Y.Z)

### **User Story**
As a [ACTOR], I want to [ACTION], so that [BENEFIT]

### **Acceptance Criteria**
- ✅ Criterion 1
- ✅ Criterion 2
- ✅ Criterion 3

### **Functional Flow**
[Step-by-step user journey with ASCII diagrams]

### **Data Model**
[JSON schema showing data structure]

### **API Specification**
- POST/GET/PUT endpoint
- Request payload
- Response payload
- Error codes

### **Technical Requirements**
- Integrations
- Performance requirements
- Security requirements
- Error handling

### **Success Metrics**
- KPI 1
- KPI 2
- KPI 3

### **Edge Cases & Error Handling**
- Case 1: What if user has no linked account?
- Case 2: What if network fails during transfer?
```

**This template ensures consistency and completeness.**

---

# 🎯 COMPLETE MVP FEATURE INVENTORY

## **CATEGORY 1: ACCOUNTS & PAYMENTS (20 MVP features, 960 hours)**

### ✅ DETAILED REQUIREMENTS AVAILABLE

**Part 1: KYC & Account Opening**
- 1.0.1: KYC Video Selfie (40 hrs) ✅
- 1.0.2: ID Scan & OCR (30 hrs) ✅
- 1.0.3: Address Verification (20 hrs) ✅
- 1.0.4: Income Verification (20 hrs) ✅
- 1.0.5: Sharia Preference (10 hrs) ✅
- 1.1.1: Account Type Selection (20 hrs) ✅
- 1.1.2: Demand Deposit Account (40 hrs) ✅
- 1.1.3: Call Deposit Account (30 hrs) ✅
- 1.1.4: Time Deposit (30 hrs) ✅
- 1.1.5: Welcome Flow (30 hrs) ✅
- 1.1.6: Account Funding (40 hrs) ✅

**Files:** 
- MVP_FunctionalRequirements_Category1_Accounts_Payments_Part1.md
- MVP_FunctionalRequirements_Category1_Accounts_Payments_Part2.md

### 🔄 REMAINING FEATURES (Need Detailed Requirements)

**Part 3: P2P Transfers, Domestic Transfers, Account Management**
- 1.2.1: P2P by Phone/Email (50 hrs)
- 1.2.2: Request Payment (40 hrs)
- 1.2.3: Recurring P2P (30 hrs)
- 1.2.4: P2P History (20 hrs)
- 1.3.1: Interbank Transfer (UAEDH) (50 hrs)
- 1.3.2: Bill Pay (60 hrs)
- 1.5.1: Dashboard (50 hrs)
- 1.5.2: Account Overview (20 hrs)
- 1.5.3: Transaction History (30 hrs)
- 1.5.4: Profile Management (25 hrs)
- 1.5.5: Security Settings (40 hrs)
- 1.5.6: Notification Preferences (25 hrs)

**Recommended:** Create MVP_FunctionalRequirements_Category1_Accounts_Payments_Part3.md

---

## **CATEGORY 2: CARDS (6 MVP features, 400 hours)**

### 🔄 SUMMARY REQUIREMENTS

| Feature | Hours | Description | User Stories | APIs |
|---------|-------|-------------|--------------|------|
| **2.0.1: Physical Debit Card** | 100 | Embossed EMV card, 5-day delivery, PIN on arrival | <5 deliverable, instant activation | POST /card/physical/order |
| **2.0.2: Virtual Debit Card** | 80 | Digital card usable within 30 sec, no physical | Instant activation, immediate spending | POST /card/virtual/create |
| **2.0.3: Card Controls** | 50 | Pause/lock/unlock card, real-time controls | Block fraud, temporary disable | POST /card/{id}/lock, PATCH /card/{id}/status |
| **2.0.4: Transaction Notifications** | 40 | Real-time alerts <2 sec after auth | Every card txn, configurable | POST /notifications/transaction |
| **2.0.5: PIN Management** | 30 | Set/change/reset PIN, security Q recovery | Self-service, secure flow | POST /card/{id}/pin/set, PUT /card/{id}/pin/change |
| **2.0.6: Contactless (NFC)** | 100 | Apple Pay & Google Pay support, EMV-compliant | Seamless mobile payments, PCI DSS | POST /card/tokenization/apple, POST /card/tokenization/google |

### **Key Functional Areas**

```
CARD LIFECYCLE:
  Order Physical → Wait 5 days → Receive + PIN → Activate
  
DIGITAL CARD:
  Request → Generate → Tokenize → Apple Pay/Google Pay → Spend
  
CARD CONTROLS:
  Pause → Spend blocked → Resume
  Lock → Card unusable → Unlock
  
NOTIFICATIONS:
  Txn approved → Push <2 sec → User sees merchant + amount
  
PIN MANAGEMENT:
  Set PIN on first activation
  Change PIN anytime
  Forgot PIN → Security Q → SMS code → Reset
```

### **Data Models**

```json
{
  "card": {
    "id": "uuid",
    "customer_id": "uuid",
    "card_type": "physical|virtual",
    "card_last4": "1234",
    "card_brand": "Visa",
    "status": "ordered|shipped|active|suspended|closed",
    "balance_aed": 5000,
    "limits": {
      "daily_spending_limit": 5000,
      "monthly_spending_limit": 50000,
      "contactless_limit": 200
    },
    "features": {
      "nfc_enabled": true,
      "online_transactions": true,
      "international_transactions": false
    }
  }
}
```

### **Recommended Requirements Documents**

Create: **MVP_FunctionalRequirements_Category2_Cards.md**
- Follow template with 6 features (2.0.1-2.0.6)
- Include card order flow, activation, controls, notifications
- API specs for all card operations
- PCI DSS security requirements
- Success metrics: 95%+ activation rate, <2 sec notifications

---

## **CATEGORY 3: INVESTMENTS (8 MVP features, 500 hours)**

### 🔄 SUMMARY REQUIREMENTS

| Feature | Hours | Description | User Stories | Impact |
|---------|-------|-------------|--------------|--------|
| **3.0.1: Stock Trading** | 120 | Access 1,000+ stocks, real-time quotes, <2 sec execution | Browse stocks, buy/sell, view holdings | Revenue: AED 5M+ (platform fees) |
| **3.0.2: Fractional Shares** | 80 | Buy stocks in AED 100 increments, fractional holdings | Democratize investing, low entry point | Key differentiator vs. competitors |
| **3.0.3: Islamic Screening** | 60 | Auto-filter non-compliant stocks (alcohol, gambling, banking) | Show only Sharia-compliant stocks | Competitive advantage |
| **3.0.4: Index Funds** | 50 | Access 30+ index funds (global + Islamic) | One-click diversified portfolios | Revenue: AED 3M+ (fund fees) |
| **3.0.5: Fund Performance** | 40 | Show performance vs. benchmarks (YTD, 1Y, 3Y, 5Y) | Track fund performance, compare options | Engagement driver |
| **3.1.1: Portfolio Dashboard** | 80 | View holdings, performance, allocation with real-time NAV | Unified portfolio view, performance tracking | Retention driver |
| **3.1.2: Transaction History** | 30 | All trades with timestamps, exportable for tax | Tax reporting, transaction audit trail | Compliance |
| **3.1.3: Dividend Tracking** | 40 | Track dividend payments, auto-reinvestment option | Reinvest dividends tax-efficiently | Revenue: AED 1M+ |

### **Key Functional Areas**

```
STOCK TRADING FLOW:
  Browse 1,000+ stocks
    ↓
  Apply Islamic screening (auto-filters)
    ↓
  View stock price, 52-week range, analyst ratings
    ↓
  Select quantity (fractional shares from AED 100)
    ↓
  Confirm trade
    ↓
  Execute <2 sec
    ↓
  Show confirmation + add to portfolio
  
PORTFOLIO DASHBOARD:
  Holdings summary (% allocation)
  Total gain/loss ($, %)
  Today's performance
  Top 3 performers/losers
  Real-time NAV updates
  
FUND PERFORMANCE:
  Compare funds side-by-side
  Historical performance (1Y, 3Y, 5Y, 10Y)
  Expense ratios
  Benchmark comparison (vs. S&P 500, MSCI World, etc.)
```

### **Data Models**

```json
{
  "investment_account": {
    "id": "uuid",
    "customer_id": "uuid",
    "portfolio_value_aed": 50000,
    "total_gain_loss": {
      "amount_aed": 2500,
      "percentage": 5.0
    },
    "holdings": [
      {
        "symbol": "AAPL",
        "quantity": 12.5,
        "purchase_price": 150,
        "current_price": 170,
        "value_aed": 2125,
        "gain_loss_aed": 250,
        "sharia_compliant": true
      }
    ]
  }
}
```

### **Recommended Requirements Documents**

Create: **MVP_FunctionalRequirements_Category3_Investments.md**
- Follow template with 8 features
- Include stock search/filter with Islamic screening
- Fractional share pricing model
- Portfolio dashboard real-time updates
- API specs for trading, performance, history
- Success metrics: 30%+ feature adoption, 10M+ daily quotes API calls

---

## **CATEGORY 6: UX/UI (40+ MVP features, 1,810 hours)**

### 🔄 SUMMARY REQUIREMENTS

| Feature Group | Hours | Description | Key UX Patterns |
|--------------|-------|-------------|-----------------|
| **Design System** | 120 | 40+ components, Figma library, design tokens | Reusable buttons, cards, modals, inputs |
| **Responsive Design** | 80 | Mobile-first (iPhone 12+, Samsung S21+), tablet support | Flexible layouts, touch-optimized UX |
| **Accessibility (WCAG 2.1 AA)** | 100 | Screen reader, color contrast, keyboard nav | 4.5:1 contrast, alt text, focus states |
| **Dark Mode** | 60 | Toggle dark theme, system-adaptive, eye-comfort validated | Dark palette, WCAG compliance in dark mode |
| **Prayer Times** | 40 | Show 5 daily prayers, auto-detect location, daily updates | Widget on home, full prayer calendar view |
| **Islamic Calendar** | 30 | Gregorian + Islamic dates, Islamic holidays highlighted | Show Hijri date alongside Gregorian |
| **Zakat Calculator** | 60 | Auto-calculate Zakat owed on all holdings | Q&A flow, show Zakat due by date |
| **Ramadan Mode** | 60 | Custom UX during Ramadan, prayer focus, Zakat reminders | Theme color change, prayer time alerts |
| **Islamic Financing Explainer** | 80 | Pop-ups explaining Murabaha, Ijara, Musharaka, Tawarruq | Interactive explainers, video tutorials, SSB refs |
| **Biometric Login** | 80 | Face recognition + fingerprint, <2 sec, 99.9% accuracy | Fallback to PIN, retry limits, security |
| **PIN Management** | 30 | 4-6 digit PIN, reset via security Q, pattern lock Android | Strength validation, confirm PIN entry |
| **2FA (OTP)** | 50 | SMS/Email OTP, 5-min expiry, configurable per txn type | Rate limiting, resend OTP, retry limits |
| **Session Management** | 40 | Auto-logout after 15 min inactivity, timeout warnings | Countdown timer, 2-min warning before logout |
| **Smart Push Notifications** | 60 | Configurable by type, 80% users control settings | Quiet hours, frequency caps, relevant content |
| **Email Digests** | 50 | Weekly personalized summary, curated, unsubscribe | Template, personalization, A/B testing |
| **SMS Alerts (Fraud)** | 40 | Fraud/security only, no marketing, 99.5% delivery | Fast routing, international coverage |
| **In-App Messages** | 50 | Contextual, non-intrusive, don't interrupt core flows | Timing, placement, dismissible |
| **Notification Center** | 30 | In-app notification history, filter by type, delete | Searchable, sorted by date, mark as read |
| **WhatsApp Support** | 80 | 24/7 native WhatsApp Business, <2 min response | AI + human, rich media, transcript |
| **In-App Chat** | 70 | Live chat with support, AI handoff to human | Queue management, canned responses, escalation |
| **FAQ/Help Center** | 60 | 200+ searchable articles, video tutorials, embedded | Full-text search, categorized, feedback |
| **Contextual Help** | 50 | Show help for current screen, tooltip + FAQ link | Smart triggers, smart help content |
| **Support Ticket Tracking** | 40 | View ticket status, upload docs, reference number | Real-time updates, estimated resolution time |
| **Bottom Tab Navigation** | 40 | 5-6 tabs (Home, Payments, Investments, Cards, Profile) | Customizable order, badge indicators |
| **Dashboard/Home** | 60 | Account balances, quick actions, <1 sec load | Real-time data, live balance updates |
| **Account Switcher** | 40 | Switch between multiple accounts, show balances | Quick switch, favorite accounts |
| **Search** | 80 | Full-text search (txns, beneficiaries, merchants), instant | Autocomplete, filters, history |
| **Onboarding Flow** | 50 | <3 min app open to first transaction, progressive disclosure | Step-by-step, skip options, progress bar |

### **Key UX Principles**

```
ISLAMIC UX DIFFERENTIATION:
  • Prayer times prominent (home widget, notifications)
  • Zakat visibility (calculator, auto-track)
  • Ramadan mode (visual + functional changes)
  • Islamic financing education (inline explainers)

AFFLUENT UX (Premium Tier):
  • Concierge-ready (contact mgr button)
  • Premium support (priority queue, VIP)
  • Wealth dashboard (portfolio, performance)
  • Advanced features (early access)

PERFORMANCE-FIRST:
  • Dashboard <1 sec load
  • Transactions real-time (push updates)
  • Search instant results
  • No spinners (optimistic UI)

ACCESSIBILITY:
  • WCAG 2.1 AA minimum
  • Screen reader tested (NVDA)
  • High contrast (4.5:1 minimum)
  • Keyboard navigation (Tab, Enter)
  • Color not only indicator (icons + labels)
```

### **Recommended Requirements Documents**

Create: **MVP_FunctionalRequirements_Category6_UX_UI.md**
- Follow template with 40+ features across 5 groups:
  1. Foundation (Design System, Responsive, Accessibility, Dark Mode)
  2. Islamic UX (Prayer Times, Zakat, Ramadan, Education)
  3. Authentication & Security (Biometric, PIN, 2FA, Sessions)
  4. Notifications & Support (Push, Email, SMS, Chat, FAQ, Tickets)
  5. Navigation & Journeys (Tabs, Dashboard, Switcher, Search, Onboarding)
- Include design system specs (colors, typography, components)
- Accessibility compliance checklist
- Performance budgets (load time, animation timing)
- Success metrics: 4.6★ app rating, 95%+ biometric adoption

---

# 🔄 REMAINING REQUIREMENTS DOCUMENTS TO CREATE

## **Priority Order**

Based on engineering dependencies, create these in order:

### **1. MVP_FunctionalRequirements_Category1_Accounts_Payments_Part3.md** (HIGH PRIORITY)
- Covers: P2P Transfers, Domestic Transfers, Account Management
- Hours: 280 (60 + 110 + 110)
- Blocks: All other categories depend on Account Management foundation
- Timeline: Week 1

### **2. MVP_FunctionalRequirements_Category6_UX_UI.md** (HIGH PRIORITY)
- Covers: All 40+ UX/UI features across 5 groups
- Hours: 1,810
- Parallel: Can start simultaneously with Category 1
- Timeline: Week 1-2

### **3. MVP_FunctionalRequirements_Category2_Cards.md** (MEDIUM PRIORITY)
- Covers: Physical card, virtual card, controls, notifications, PIN, NFC
- Hours: 400
- Blocks: Card order fulfillment, payment processing
- Timeline: Week 2

### **4. MVP_FunctionalRequirements_Category3_Investments.md** (MEDIUM PRIORITY)**
- Covers: Stock trading, fractional shares, Islamic screening, funds, portfolio
- Hours: 500
- Parallel: Can start after Dashboard is built
- Timeline: Week 2-3

---

# 📊 REQUIREMENTS DOCUMENT DELIVERY CHECKLIST

**What Product Team Must Deliver:**

### **For Each Feature:**
- ✅ User Story (As a [actor], I want to [action], so that [benefit])
- ✅ Acceptance Criteria (3-5 testable, measurable criteria)
- ✅ Functional Flow (step-by-step user journey with ASCII diagram)
- ✅ Data Model (JSON schema with all required fields)
- ✅ API Specification (request/response for each endpoint)
- ✅ Technical Requirements (integrations, performance, security)
- ✅ Success Metrics (KPIs, monitoring dashboards)
- ✅ Edge Cases & Error Handling (at least 3 scenarios)
- ✅ Dependencies (what must be built first)

### **Documentation Quality Standards:**
- ✅ Clarity: Use simple language, avoid jargon
- ✅ Completeness: No ambiguity, engineers can build from spec
- ✅ Consistency: Follow template across all features
- ✅ Testability: Each acceptance criterion is verifiable
- ✅ Security: Document security requirements explicitly
- ✅ Performance: Include SLAs and performance budgets

---

# 🔗 DEPENDENCIES & CRITICAL PATH

## **Feature Dependency Graph (MVP)**

```
KYC (1.0)
├─ KYC Video Selfie
├─ ID Scan & OCR
├─ Address Verification
├─ Income Verification
└─ Sharia Preference
    ↓
    BLOCKS: Account Opening (1.1)
    
Account Opening (1.1)
├─ Account Type Selection
├─ Demand Deposit Account ← PRIMARY
├─ Call Deposit Account
├─ Time Deposit
├─ Welcome Flow
└─ Account Funding
    ↓
    BLOCKS: All features downstream

Dashboard & Navigation (1.5 + 6)
├─ Dashboard/Home (real-time balance)
├─ Account Overview
├─ Transaction History ← Shows all txns
├─ Security Settings
├─ Notification Preferences
├─ Bottom Tab Navigation
├─ Account Switcher
└─ Search (find txns/beneficiaries)
    ↓
    BLOCKS: All other features (need to show results)

P2P Transfers (1.2)
├─ P2P by Phone/Email (depends on: Account created)
├─ Request Payment
├─ Recurring P2P
└─ P2P History (depends on: Dashboard built)
    ↓
    BLOCKS: Bill Pay (uses same transfer logic)

Domestic Transfers (1.3)
├─ Interbank Transfer (UAEDH)
└─ Bill Pay (50+ billers)
    ↓
    Parallel: Cards can start now

Cards (2.0)
├─ Physical Debit Card (depends on: Account created)
├─ Virtual Debit Card (instant)
├─ Card Controls
├─ Transaction Notifications
├─ PIN Management
└─ Contactless (NFC)
    ↓
    Parallel: Investments can start

Investments (3.0)
├─ Stock Trading (depends on: Account created)
├─ Fractional Shares
├─ Islamic Screening
├─ Index Funds
├─ Fund Performance
├─ Portfolio Dashboard
├─ Transaction History
└─ Dividend Tracking
    ↓
    All core features ready

UX/UI (6.0) — PARALLEL WITH ALL ABOVE
├─ Design System (Week 1, blocks all frontend)
├─ Responsive Design
├─ Accessibility
├─ Dark Mode
├─ Islamic UX Features
├─ Auth & Security
├─ Notifications
└─ Support Integration
    ↓
    All screens ready
```

## **Critical Path (Minimum)**

```
Week 1:
  • Design System ← BOTTLENECK (120 hrs)
  • KYC (1.0) ← PARALLEL (120 hrs)
  
Week 2:
  • Account Opening (1.1) ← DEPENDS ON KYC (190 hrs)
  • Dashboard (1.5) ← DEPENDS ON ACCOUNT (60 hrs)
  
Week 3-4:
  • P2P Transfers (1.2) ← DEPENDS ON ACCOUNT (140 hrs)
  • Transfers (1.3) ← DEPENDS ON ACCOUNT (110 hrs)
  • Cards (2.0) ← DEPENDS ON ACCOUNT (400 hrs)
  
Week 4-6:
  • Investments (3.0) ← DEPENDS ON ACCOUNT (500 hrs)
  
Week 6-12:
  • Full UX Integration (1,810 hrs)
  • Testing & Hardening (400 hrs)
  • MVP Launch (March 2027)
```

**Critical Bottleneck:** Design System (must complete Week 1, blocks all frontend work)

---

# ✅ NEXT STEPS FOR PRODUCT TEAM

### **Immediate (This Week)**

1. **Review & Validate** existing documents:
   - MVP_FunctionalRequirements_Category1_Accounts_Payments_Part1.md ✅
   - MVP_FunctionalRequirements_Category1_Accounts_Payments_Part2.md ✅
   - This master index & framework

2. **Create Part 3 & Remaining Documents** (following template):
   - Part 3: P2P, Transfers, Account Mgmt (HIGH PRIORITY)
   - Category 6: All UX/UI features (HIGH PRIORITY)
   - Category 2: Cards (MEDIUM PRIORITY)
   - Category 3: Investments (MEDIUM PRIORITY)

3. **Engineering Kickoff**:
   - Share all requirement documents
   - Answer technical questions
   - Finalize API specs
   - Create Jira epics/stories from features

### **Engineering Handoff**

Each feature becomes a Jira epic with:
- User story (from requirements)
- Acceptance criteria (from requirements)
- Functional spec link (to this document)
- Technical spec (from API section)
- Success metrics (KPIs to track)
- Estimate (hours from backlog)

---

# 📞 QUESTIONS FOR CLARIFICATION

If product team needs to clarify requirements with design/compliance:

1. **Authentication Flow**: Should SMS code expire in 5 or 10 minutes?
2. **Islamic Screening**: Which Sharia Board rulings to follow (AAOIFI, local?)
3. **Card Design**: How many custom designs to support? (suggested: 10+)
4. **Prayer Times**: Should app show only local times or allow city selection?
5. **Support Response Time**: What's the SLA? (<2 min target achievable?)
6. **Transaction Limits**: Confirmed max transfer AED 100K/txn?
7. **Notification Frequency**: Caps on alerts? (suggested: 10/day max)

---

**Status:** ✅ **MASTER FRAMEWORK COMPLETE**

**Total Work Remaining:** 3,150 hours of detailed requirements to be documented

**Timeline:** 2-3 weeks to complete all functional requirements documents

**Next:** Product team creates Category 1 Part 3, then Categories 2, 3, 6 following this template

---

**END OF MASTER INDEX & FRAMEWORK**