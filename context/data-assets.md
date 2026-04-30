# MoneyLion Data Assets

MoneyLion has access to comprehensive consumer data that powers personalization and product recommendations. This document outlines the data we collect, how we use it, and associated privacy/security considerations.

---

## Data Categories

### 1. Personal Identifiable Information (PII)

**What We Collect:**
- Full legal name
- Email address
- Social Security Number (SSN)
- Physical address (current and previous)
- Phone numbers (mobile and landline)
- Date of birth

**Primary Uses:**
- Identity verification
- Account creation and authentication
- Credit checks and product applications
- Communication with users
- Fraud prevention

**Privacy Considerations:**
- Highest security classification
- Encrypted at rest and in transit
- Strict access controls
- Compliance with GLBA, CCPA, GDPR

---

### 2. Credit Data

**What We Collect:**
- **Credit Scores**: FICO scores, VantageScore
- **Credit Reports**: Full credit bureau data
- **Tradelines**: Credit cards, loans, mortgages
  - Account types
  - Credit limits
  - Current balances
  - Payment history
  - Account age
  - Account status (open/closed)
- **Credit Attributes**:
  - Total available credit
  - Credit utilization rates
  - Number of hard inquiries
  - Derogatory marks
  - Collections accounts
  - Bankruptcies, liens, judgments

**Primary Uses:**
- Product eligibility determination
- Personalized product recommendations
- Credit score improvement tracking
- Risk assessment for internal products
- Pre-qualification for partner offers

**Compliance Requirements:**
- FCRA (Fair Credit Reporting Act) compliance
- Permissible purpose for credit pulls
- Consumer consent required
- Adverse action notices when applicable
- Secure storage and limited access

---

### 3. Financial Data (Open Banking)

**What We Collect:**

#### Account Data
- **Bank Accounts**: Checking, savings, money market
- **Account Balances**: Current and historical
- **Transactions**: Full transaction history
  - Date, amount, merchant
  - Category classification
  - Recurring vs. one-time

#### Income Data
- Salary and wage deposits
- Gig economy earnings
- Government benefits
- Investment income
- Other income sources

#### Cash Flow Analysis
- Income patterns and frequency
- Expense patterns
- Savings rate
- Available cash after bills

#### Bills and Subscriptions
- Recurring bill payments
- Subscription services
- Average monthly obligations
- Payment timing

**Data Sources:**
- Plaid, Yodlee, or similar aggregators
- Direct bank API connections
- User-linked bank accounts

**Primary Uses:**
- Income verification (without paystubs)
- Affordability assessment
- Cash flow-based lending decisions
- Savings product recommendations
- Bill negotiation opportunities
- Subscription optimization

**Privacy Considerations:**
- Bank-level encryption
- Secure OAuth connections
- Read-only access (no write capabilities)
- Consumer can revoke access anytime
- Clear disclosure of data usage

---

### 4. Behavioral Data

**What We Collect:**

#### App Engagement
- Time spent on different screens
- Content viewed and read
- Articles clicked and time spent reading
- Quiz participation and results
- Feature usage patterns
- Navigation paths

#### Community Activity
- Posts created
- Comments and replies
- Topics engaged with
- Community reactions (likes, shares)
- Frequency of participation

#### Self-Reported Data
- Financial goals (save for home, pay off debt, etc.)
- Areas of interest (investing, credit building, etc.)
- Risk tolerance
- Life stage indicators
- Financial literacy self-assessment

#### Product Interactions
- Products viewed
- Applications started vs. completed
- Drop-off points in application flow
- Search queries
- Filters applied

**Primary Uses:**
- Personalized content recommendations
- Product recommendation refinement
- User segmentation
- A/B testing and experimentation
- Churn prediction
- Feature prioritization

**Privacy Considerations:**
- Aggregated and anonymized for analytics
- Used to improve user experience
- Not sold to third parties
- Clear opt-out mechanisms

---

## How We Use Data for Personalization

### Product Matching Algorithm

`
User Profile = PII + Credit Data + Financial Data + Behavioral Data
    â†“
Match Against Product Eligibility Criteria
    â†“
Rank by Likelihood of Approval
    â†“
Filter by User Goals and Interests
    â†“
Personalized Product Recommendations
`

### Key Personalization Use Cases

1. **Credit Card Recommendations**
   - Credit score determines eligibility
   - Spending patterns (from transactions) suggest best rewards categories
   - Existing cards (from credit report) avoid duplicates

2. **Loan Matching**
   - Credit score and history determine rates and approval odds
   - Income and cash flow determine affordability
   - Debt-to-income ratio from comprehensive data

3. **Savings Products**
   - Cash flow analysis identifies savings capacity
   - Current balances show need for better rates
   - Goals indicate timeline and risk tolerance

4. **Insurance Offers**
   - Existing policies from transaction data
   - Renewal dates trigger recommendations
   - Demographic data for rate estimates

5. **Content Personalization**
   - Topics based on self-reported interests
   - Financial literacy level from quiz results
   - Engagement patterns inform content strategy

---

## Data Quality and Fallback Strategies

### When Data is Incomplete

**Missing Credit Data:**
- Offer thin-file or no-credit-history products
- Suggest credit building products
- Use alternative data sources

**No Open Banking Connection:**
- Request income documentation
- Use stated income (with verification later)
- Limit to products with less stringent requirements

**Limited Behavioral Data (New Users):**
- Use demographic-based recommendations
- Show popular products
- Collect preferences through onboarding quiz

### Data Refresh Frequency

- **Credit Data**: Monthly soft pulls, hard pulls on application
- **Financial Data**: Daily syncs for connected accounts
- **Behavioral Data**: Real-time collection
- **PII Updates**: User-initiated or verification-required events

---

## Privacy and Security

### Compliance Frameworks

**FCRA (Fair Credit Reporting Act)**
- Permissible purpose for credit data use
- Consumer rights and disclosures
- Adverse action notifications

**GLBA (Gramm-Leach-Bliley Act)**
- Financial institution privacy requirements
- Safeguards for customer information
- Privacy notice requirements

**CCPA (California Consumer Privacy Act)**
- Right to know what data is collected
- Right to delete personal information
- Right to opt-out of data sale
- Non-discrimination for exercising rights

**GDPR (for applicable users)**
- Explicit consent requirements
- Right to access and portability
- Right to erasure
- Data protection by design

### Security Measures

**Encryption:**
- AES-256 encryption at rest
- TLS 1.3 for data in transit
- Encrypted backups

**Access Controls:**
- Role-based access control (RBAC)
- Principle of least privilege
- Multi-factor authentication for employees
- Audit logs for all data access

**Monitoring:**
- Real-time fraud detection
- Anomaly detection for unusual access patterns
- Regular security audits
- Penetration testing

### User Control and Transparency

**What Users Can Do:**
- View what data we have
- Update or correct their information
- Delete their account and data
- Opt-out of marketing communications
- Disconnect bank account links
- Control community visibility

**How We're Transparent:**
- Clear privacy policy
- In-app explanations of data usage
- Consent flows before data collection
- Regular privacy updates
- Accessible privacy settings

---

## Data Ethics and Responsible Use

### Our Commitments

1. **Use Data to Help, Not Exploit**
   - Recommendations serve user's financial health
   - No predatory product suggestions
   - Disclosure of partner relationships

2. **Maintain User Trust**
   - Never sell personal data to third parties
   - Partner data sharing only with consent
   - Clear value exchange for data provided

3. **Algorithmic Fairness**
   - Regular bias testing in recommendation algorithms
   - Ensure equal access to financial products
   - Monitor for discriminatory outcomes

4. **Data Minimization**
   - Only collect data we actually use
   - Delete data when no longer needed
   - Clear retention policies

---

## Data as a Competitive Advantage

### Why Our Data is Valuable

1. **Comprehensive Profile**: Most competitors have only credit data or only transaction data - we have both
2. **Real-Time Insights**: Open banking provides current financial picture
3. **Behavioral Context**: Understanding user goals and interests improves matching
4. **Longitudinal Data**: Track user financial journey over time

### Benefits for Stakeholders

**For Consumers:**
- More relevant product recommendations
- Higher approval rates (better matching)
- Better financial outcomes

**For Demand Partners:**
- Higher quality leads
- Better conversion rates
- Lower acquisition costs

**For MoneyLion:**
- Product differentiation
- Higher conversion and revenue
- Platform defensibility
