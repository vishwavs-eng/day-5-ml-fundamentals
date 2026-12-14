# Proposal 2 - Extract Data from Invoices

## 1. Problem
Accounts team manually types data from 200 invoices per day into Excel - Invoice Number, Date, Vendor, Total Amount, GST. This takes 4 hours daily, 8% typing errors happen, GST filing gets delayed. Team is bored of repetitive typing work.

## 2. Recommended Approach
**OCR + LLM / Document AI (Extraction + Validation).**

Flow: Invoice PDF/Image -> OCR reads text -> LLM extracts fields (Invoice No, Date, Vendor, Amount, GST) in JSON format -> Rule-Based Validation checks totals -> Human approves if mismatch.

Why not Rule-Based / Regex only? Every vendor has different invoice format. Regex breaks when format changes. LLM understands layout + meaning - "Total", "Grand Total", "Amount Payable" all mean same.

Why not Fine-tuning? Invoice formats keep changing, new vendors come daily. Fine-tuning needs retraining for every new format. LLM with few-shot prompting handles new formats without retraining.

## 3. Data Requirements
- 500 sample invoices (PDF + Image) from 20+ different vendors, in English + Tamil
- Gold labels: Correct Invoice No, Date, Amount, GST for those 500 invoices
- Validation rules: GST = 18% of taxable, Total = Subtotal + GST, Date must be valid
- Access: Invoices contain vendor bank details - must be stored securely, only accounts team access

## 4. Evaluation Metric
- **Field-Level Accuracy (Target: 95%+):** Each field (Invoice No, Amount, GST) must be correct. One wrong digit in Amount is a big loss.
- **Exact Match Rate (Target: 90%+):** How many invoices have ALL fields 100% correct with zero errors?
- **Extraction Time (Target: <5 sec/invoice):** Manual takes 2 minutes, system must be 20x faster.
- **Hallucination Rate (Target: <1%):** LLM must NOT invent an Invoice Number if it is missing. Must return "Not Found".

We will test on 100 unseen invoices from new vendors.

## 5. Estimated Build Time - 12 Days
- Day 1-3: Collect 500 invoices + Create gold labels + OCR setup
- Day 4-6: Build LLM Extraction Prompt + JSON output + Few-shot examples
- Day 7-8: Build Validation Rules + Confidence scoring
- Day 9-10: Build Human Review UI (Approve / Correct)
- Day 11: Test on new vendors + Fix errors
- Day 12: Deploy + Handover

**What Client Must Provide:** 500 sample invoices, Chart of Accounts, GST rules, access to Tally/Excel.

## 6. Key Trade-offs

**Main Trade-off: Automation vs Accuracy**
Fully automatic is fast but risky - if Amount is wrong by Rs.1000, company loses money. So we use Human-in-the-Loop: If LLM confidence is high (>95%) and validation passes, auto-approve. If low confidence or total mismatch, send to human. We trade 10% speed for 99% accuracy.

**Where Human Should Be Involved:**
- Accounts person reviews all invoices above Rs.50,000.
- Human reviews all low-confidence extractions.
- Human corrects errors - those corrections become training data for next version.
- Final GST filing is ALWAYS done by human, system only prepares data.
## 7. Assumptions

1. We assumed the 500 sample invoices and their gold labels are correct. If labels are wrong, the model will learn incorrectly.
2. We assumed most invoices will be clear scans or PDFs. If invoices are handwritten, OCR accuracy will drop.
3. We assumed there are only around 20 vendor formats. If new vendors come daily, extra time will be needed to handle them.
4. We assumed the accounts team will have time for human review. This is not a fully automatic system.
5. We assumed the client will provide access to Tally / Excel. Without this access, integration cannot be completed.