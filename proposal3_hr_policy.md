# Proposal 3 - Answer HR Policy Questions

## 1. Problem
200 employees ask HR the same questions daily - "How many casual leaves?", "What is maternity leave policy?", "How to claim PF?". HR team spends 2-3 hours/day answering repetitive questions. Answers are sometimes inconsistent because policies change. Employees need instant, accurate answers 24x7 from the official policy documents.

## 2. Recommended Approach
**RAG + LLM (Retrieval-Augmented Generation).**

Flow: Employee asks question -> System searches policy PDFs (Retriever) -> Top 3 relevant chunks sent to LLM -> LLM answers ONLY from those chunks + cites source page.

**Why Not Fine-Tuning?**
Fine-tuning means training the LLM on policy docs. It is expensive, takes weeks, and when policy changes (e.g., leave increases from 12 to 15), we must retrain the whole model. With RAG, we just update the PDF and the answer updates instantly. Fine-tuning also still hallucinates. RAG is cheaper, faster to update, and more accurate for factual questions.

**Why Not Plain Keyword Search?**
Keyword search (Ctrl+F) fails if employee asks "Can I take leave for my sister's wedding?" - the document says "Casual Leave" but does not contain the word "sister" or "wedding". Keyword search returns nothing. RAG uses embeddings (semantic search) and understands meaning, not just exact words. It also gives a direct answer in simple language, not just a PDF link.

## 3. Data Requirements
- **Policy PDFs:** Leave Policy, Attendance, PF & Gratuity, Health Insurance, Code of Conduct, Travel Policy. Must be latest version, with version number and date.
- **Update Frequency:** Policies updated quarterly or on change. HR must upload new PDF, old version archived. System re-indexes within 1 hour.
- **Access Control by Employee Grade:** Critical. Interns should NOT see Manager salary / ESOP policy. Grade A/B/C documents tagged. Retriever filters by employee grade before answering. If employee asks for restricted policy, system replies "You don't have access, please contact HR."

## 4. Evaluation Metric
- **Faithfulness (Target: 0.90+):** Does the answer actually come from the retrieved document? No hallucinated facts. Measured by checking if every claim in answer is supported by source chunk.
- **Answer Relevancy (Target: 0.85+):** Does the answer actually solve the employee's question? Not just related text.
- **Retrieval Precision (Target: 0.85+):** Out of top 3 chunks retrieved, how many are actually relevant? If retrieval is wrong, answer will be wrong.

We will test on 50 gold Q&A pairs prepared by HR before launch.

## 5. Estimated Build Time - 10 Days
- Day 1-2: Collect + Clean PDFs, chunking, embedding
- Day 3-4: Build Retriever + Access-control filter
- Day 5-6: LLM prompt + Citation + "I don't know" fallback
- Day 7-8: Testing with HR gold set + Fix hallucination
- Day 9: UI (Chat on Intranet / Slack) + Logging
- Day 10: Pilot with 20 employees + Handover

**What Client Must Provide:** Latest policy PDFs, list of employees with grade, 50 sample questions with correct answers.

## 6. Key Trade-offs

**Main Trade-off: Hallucination Risk vs Speed**
LLM alone is fast but hallucinates policy numbers (e.g., says 20 leaves instead of 12). That is dangerous for HR. RAG reduces hallucination by grounding answer in document, but adds 1-2 sec retrieval time. We accept slightly slower speed for accuracy. We also add strict prompt: "If answer not in document, say I don't know."

**Where Human Should Be Involved:**
- HR reviews answers weekly from logs, corrects wrong answers.
- Sensitive topics (termination, harassment, salary dispute) - System must NOT answer, must escalate to HR human directly.
- Any answer with low retrieval confidence (<70%) goes to HR for manual reply.

## Bonus: Rough Monthly Cost Estimate (200 employees x 5 questions = 1,000 questions/month)
- Embeddings (one-time + updates): ~$2/month
- Vector Database (Pinecone / Chroma Cloud): ~$0-10/month (small data)
- LLM API (GPT-4o-mini / Gemini Flash, ~800 tokens/question): 1,000 x $0.001 = ~$1/month
- Hosting (Render / Cloud): ~$10/month
- **Total: ~$15-25/month (approx Rs.1,250-2,000/month)**
- Much cheaper than 1 HR executive spending 2 hours/day (~Rs.15,000/month value).
## 7. Assumptions

1. We assumed HR will provide the latest policy PDFs with version and date. If PDFs are outdated, answers will be wrong.
2. We assumed HR will provide correct employee grade list (Intern / Grade A / B / C). If this list is wrong, access control will fail.
3. We assumed policies will be updated only quarterly or on major change. If policies change daily, re-indexing will be difficult.
4. We assumed employees will ask questions mainly in English. If questions come in Tamil / Tanglish, accuracy may drop.
5. We assumed HR will review logs weekly and correct wrong answers. Without this review, errors will continue.