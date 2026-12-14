# Proposal 4 - Personalised Email Drafts

## 1. Problem
Sales team sends 100 follow-up emails per day. Every email is typed manually. Senior staff writes good emails but takes 5 mins per email. Junior staff writes fast but emails are generic copy-paste. Customers feel not valued. Company wants personalised, on-brand emails at scale without increasing team size.

## 2. Recommended Approach
LLM Generation + Structured Prompt + CRM Data + Human-in-the-Loop Approval.

Flow: CRM Data -> Structured Prompt -> LLM Draft -> Sales Person Reviews/Edits -> Click Send

Example Prompt: "Write a follow-up email for Rajesh. Product: Demo done on 10 Dec. Tone: Friendly, short. Goal: Book a call this week. Do not promise discount."

Why Human Approval? LLM can write wrong facts like wrong price or wrong product name. Human must approve before sending. This keeps quality and trust.

Why Not Template Only? Templates are same for everyone. LLM personalises using customer name, last meeting, and interest.

## 3. Data Requirements
- Customer fields from CRM: Name, Company, Last Meeting Date, Product Interest, Last Email Reply
- Tone guidelines: Friendly, short (100-120 words), no spam words, company signature
- 20 approved sample emails from senior sales person
- List of forbidden promises: No discount, price, or delivery date without approval

## 4. Evaluation Metric
- Human Rating (Target: 4.2 / 5 or above): Sales head rates 50 drafts on helpfulness and tone
- Edit Distance (Target: Less than 30% edit): How much human changes the draft. Less edit = better draft
- Tone Checklist (Target: 90% pass): Friendly? Short? No wrong facts? Correct name?
- Approval Rate (Target: 80%+): % of drafts sent without major rewrite

## 5. Estimated Build Time - 6 Days
Day 1: Collect CRM fields, tone guidelines, 20 sample emails
Day 2-3: Build structured prompt and test with 20 leads
Day 4: Build review screen in CRM / Email tool
Day 5: Test with sales team, measure rating and edit distance
Day 6: Deploy and handover

What Client Must Provide: CRM access, 20 approved emails, tone guidelines.

## 6. Key Trade-offs
Personalisation vs Privacy: More personalisation needs more customer data. We will use only name, company, and last meeting. No personal phone or private data.

Cost vs Quality: LLM cost is approx Rs.2-3 per email. For 100 emails/day = Rs.6,000-9,000/month. Cheaper than hiring staff, but cost will increase if we use big models.

Risk of Wrong Facts: LLM may add wrong price or date. Solution: Human approval is compulsory. System will never auto-send.

## 7. Assumptions
1. We assumed CRM data is updated and correct. If CRM data is wrong, email will be wrong.
2. We assumed senior sales person will give 20 good sample emails. Without good samples, tone will be poor.
3. We assumed sales team will review every draft before sending. If they auto-send without checking, risk will increase.
4. We assumed emails will be in English only. Tamil / Tanglish emails may need extra work.
5. We assumed client will not promise discount or price in emails without approval.