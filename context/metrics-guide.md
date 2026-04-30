# MoneyLion Metrics Guide for Problem Validation

## Purpose

This guide helps you identify **specific metrics to investigate** when validating problem statements for features or initiatives. Use this when you don't have data yet but need to back up your assumptions.

---

## Metrics Framework by Problem Type

### User Experience Problems

**"Users are confused/frustrated with [feature]"**

Investigate:
- Drop-off rate at specific screen (e.g., 45% abandon at step 2 of application)
- Time spent on screen (unusually high = confusion)
- Support ticket volume related to feature
- App store reviews mentioning confusion
- User testing session recordings (time to complete task, errors made)
- Click patterns showing users trying multiple paths

**"Users can't find [feature/product]"**

Investigate:
- Search queries in app (what they're searching for)
- Feature discovery rate (% of users who find it within first week)
- Click-through rate on navigation items
- Heatmap data showing where users are clicking
- Path analysis showing common navigation patterns

**"Users aren't engaging with [feature]"**

Investigate:
- DAU/MAU for the feature
- Feature usage vs. total active users (penetration rate)
- Repeat usage rate (% who use more than once)
- Time since last use distribution
- Session duration when feature is used

---

### Product Gap Problems

**"Users need [new capability]"**

Investigate:
- Feature request frequency in support, community, surveys
- Workaround usage (are they using hacks to accomplish something?)
- Churn survey mentions of missing feature
- Competitive feature adoption rates
- User interview quotes about unmet needs
- Search queries for related terms

**"Users are using competitor for [specific need]"**

Investigate:
- Market share data
- User survey: "Which other apps do you use for [X]?"
- Competitive feature comparison
- App install data (if available)
- User interview mentions of competitor usage
- Community posts comparing MoneyLion to competitors

---

### Conversion/Revenue Problems

**"Users aren't converting on [product/offer]"**

Investigate:
- Conversion funnel: impression â†’ click â†’ apply â†’ complete
- Drop-off at each funnel step
- Conversion rate vs. other similar products (benchmark)
- Approval rate (if low, users may be discouraged)
- Comparison to industry benchmarks
- Partner feedback on application quality

**"Revenue opportunity from [segment/feature]"**

Investigate:
- Addressable user count (how many users fit criteria?)
- Average revenue per conversion for similar products
- Historical revenue from related features
- Partner commission rates or CPA
- Market size and our current share
- Conversion rate assumptions based on similar features

---

### Personalization Problems

**"Recommendations aren't relevant"**

Investigate:
- Click-through rate on recommendations
- Application completion rate from recommendations
- Approval rate on recommended products
- User feedback: "Was this helpful?" ratings
- Time spent evaluating recommendations
- Comparison shopping behavior (viewing many vs. few)

**"We're not leveraging [data type] effectively"**

Investigate:
- Data availability rate (% of users with this data)
- Current usage of data in algorithms
- A/B test results when adding/removing data signals
- Correlation between data point and conversion
- Partner feedback on lead quality
- Approval rates segmented by data availability

---

### Partner/Marketplace Problems

**"Partners aren't getting quality leads"**

Investigate:
- Application approval rates by partner
- Partner satisfaction scores or feedback
- Cost per acquisition vs. target
- Lead-to-funding conversion rate
- Partner churn rate
- Partner feedback themes

**"Supply partners aren't seeing ROI"**

Investigate:
- Traffic sent to partner properties
- Conversion rate on partner sites
- Revenue generated per partner
- Partner engagement trends over time
- Competitive pricing for similar traffic

---

## MoneyLion-Specific Data Sources

### Analytics Platforms
- **Amplitude/Mixpanel**: User behavior, funnels, cohorts
- **Looker/Tableau**: Business metrics, revenue dashboards
- **Google Analytics**: Web traffic and conversion

### User Feedback
- **Support Tickets** (Zendesk/Intercom): Search for keywords, categorize themes
- **App Store Reviews**: Sentiment analysis, keyword extraction
- **NPS Surveys**: Score trends, verbatim comments
- **User Research Repository**: Interview findings, usability test results
- **Community Platform**: Post volume, engagement, sentiment

### Product Data
- **Application Database**: Application rates, approval rates, funding rates
- **Credit Data**: Score distributions, tradeline analysis (aggregated)
- **Financial Data**: Transaction patterns, income ranges, cash flow
- **Behavioral Data**: Content views, time spent, navigation paths

### Partner Data
- **Partner Dashboards**: Lead quality, conversion rates, revenue
- **Partner Feedback**: Quarterly business reviews, ad-hoc feedback
- **Engine Network Data**: Performance benchmarks across partners

---

## How to Specify Metrics for Investigation

### Template for Analytics Queries

"Pull [metric] for [user segment] over [time period], segmented by [dimension]"

**Examples:**
- "Pull conversion rate for personal loan applications for users with credit scores 600-700 over last 90 days, segmented by income bracket"
- "Pull drop-off rate at each application step for mobile users in past 30 days"
- "Pull feature usage DAU for InstaCash users vs. non-InstaCash users over Q4"

### Template for User Research

"Interview [number] users who [behavior/characteristic] to understand [research question]"

**Examples:**
- "Interview 8-10 users who abandoned credit card applications at step 3 to understand what caused them to drop off"
- "Survey 500 users with credit scores below 650 asking what financial goals they're trying to achieve"

### Template for A/B Test Insights

"Review historical A/B tests related to [area] to understand [specific question]"

**Examples:**
- "Review tests on application form length to see impact on completion rate"
- "Analyze past personalization tests to benchmark expected lift"

---

## Red Flags: When You Need More Data

**Weak Problem Statement:**
> "Users might want better loan recommendations"

**What's Missing:**
- How do we know users find current recommendations insufficient?
- What evidence suggests this is a real problem?

**Strong Problem Statement:**
> "68% of users who view loan recommendations don't click through, and support tickets show 200+ monthly complaints about seeing loans they don't qualify for. Competitor Lender X has 15% click-through on similar features, suggesting a 7%pt improvement opportunity."

---

## Action Plan When Data is Missing

1. **Identify the Gap**: What specific data point would prove/disprove the problem?

2. **Find the Source**: Where does that data live? (analytics, database, research, external)

3. **Specify the Query**: Write out the exact metric or analysis needed

4. **Estimate Effort**: Can we get this in days, weeks, or need a research project?

5. **Set a Threshold**: What would the data need to show to justify moving forward?

**Example:**
1. **Gap**: Don't know if users are confused by savings account filters
2. **Source**: Amplitude (track filter interactions), User interviews
3. **Query**: "Track filter_used event, see how many times users toggle filters before viewing a product. Interview 5 users who used filters 3+ times."
4. **Effort**: Analytics query = 1 day, Interviews = 1-2 weeks
5. **Threshold**: If >40% of users toggle filters 3+ times, or interviews show consistent confusion, then redesign is warranted

---

## Quick Reference: Common Metrics by Category

### Engagement
- DAU, MAU, WAU
- Session duration
- Screens per session
- Return rate (D1, D7, D30)
- Feature adoption rate
- Stickiness (DAU/MAU)

### Conversion
- Funnel conversion rate
- Application start rate
- Application completion rate
- Approval rate
- Funding rate
- Time to convert

### Revenue
- Revenue per user (RPU)
- Revenue per conversion
- Take rate
- Lifetime value (LTV)
- Customer acquisition cost (CAC)
- LTV:CAC ratio

### Quality
- Approval rate (by partner, product, segment)
- Support ticket volume
- App store rating
- NPS score
- Churn rate
- Error rates

### Personalization
- Click-through rate
- Relevance rating
- Match accuracy
- Approval rate on recommendations
- Diversity of product views

---

## Tips for Using This Guide

1. **Start Broad, Then Narrow**: Begin with high-level metrics, then dig into specifics
2. **Compare to Benchmarks**: Always contextualize metrics (industry, competitors, our other features)
3. **Triangulate**: Use multiple data sources to validate the problem
4. **Be Specific**: "Conversion rate increased" is weak; "Personal loan application completion increased from 34% to 41%" is strong
5. **Suggest HOW to Get Data**: Don't just ask "What's the conversion rate?" - suggest the analytics query or research method
