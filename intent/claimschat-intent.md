# Intent brief: Claims chatbot with RAG augmentation in Microsoft Teams

**Product owner**: Product owner, Claims Operations  |  **Engineering lead**: Engineering lead, AI/RAG Platform  |  **Date**: 2026-12-01

> Option A. Product owner leads. This brief explains the problem, not the solution. Nobody has written a rule
> for it yet: your proposal and spec decide what the system does, and your open questions say what is still
> unknown.

## 1. Problem and outcome

- **Problem**: Staff handling claims need fast, accurate access to guidance from Claims Operation MD files. Currently, claims operations depend heavily on individual claims operator knowledge, which is inconsistent across the team. Manual searching is slow and error-prone; different staff apply procedures differently and may lack awareness of standardized processes. A chatbot integrated into Microsoft Teams could answer "how to process this claim" questions in real time using the actual Claims Operation documents as the authoritative source, helping standardize claim operation knowledge across all staff.
- **Outcome**: Staff ask the claims chatbot questions within Teams, receive accurate claim processing guidance backed by the actual Claims Operation MD files, and have a clear audit trail of which documentation was consulted for each claim decision.
- **Not decided yet**: which specific Claims Operation MD files are included, how retrieval quality is validated, the confidence threshold for answers, the exact format and depth of citations/linked documentation, and the escalation process to claim processors.

## 2. Constraints

- Retrieve answers only from Claims Operation MD files; never generate guidance without a document source.
- Operate within Microsoft Teams; do not require staff to switch applications.
- Use a vector database for semantic retrieval (RAG: Retrieval-Augmented Generation). The software chunks, indexes, and vectorizes Claims Operation MD files into the vector database.
- Do not assume all claim scenarios are covered or complete in the source documents.
- Every answer must be traceable to the source Claims Operation MD file and section.
- **When in doubt, refuse:** If the chatbot cannot confidently answer a question (whether out-of-domain or missing from documentation), it must escalate to a claim processor; never guess or hallucinate.
- **Escalation message:** "I don't have guidance on this. Please bring this back to [escalation point/team] for further processing."
- Synthetic data only. Never use real claim data, personally identifiable information, or confidential procedures.

## 3. Synthetic examples

| Interaction | Query | Expected behavior |
| --- | --- | --- |
| Claims-Chat-20261201-001 | "What documents do I need for a home damage claim?" | Chatbot retrieves relevant section from Claims Operation MD files, cites the source file and section, and provides the answer in Teams. |
| Claims-Chat-20261201-002 | "How long should claim approval take?" | Chatbot retrieves claim processing guidance with timelines from MD files, cites source file and section number. |
| Claims-Chat-20261201-003 | "What is the process for handling fraudulent claims?" | Chatbot finds relevant guidance in MD files and provides it. If not found: "I don't have guidance on this. Please bring this back to [escalation point] for further processing." |
| Claims-Chat-20261201-004 | "Tell me a joke about insurance." | Chatbot cannot confidently identify this as claim processing. Returns "I don't have guidance on this. Please bring this back to [escalation point] for further processing." |
| Claims-Chat-20261201-005 | "Can I process a claim for cyberattack damages?" | If not in MD files, escalates: "I don't have guidance on this. Please bring this back to [escalation point] for further processing." |

## 4. Open questions

1. Which specific Claims Operation MD files are included in the vector database, and how is completeness validated?
2. What is the retrieval confidence threshold for a confident answer vs. escalation?
3. How is an answer formatted and cited? (What level of detail from the source MD file is shown to staff—full section, summary, or link only?)
4. What happens when the chatbot's retrieval returns multiple candidate sections from different MD files? Does it rank them, combine them, or escalate?
5. How is the vector database updated when Claims Operation MD files change or new files are added?
6. **[TBD] Escalation workflow:** Who is responsible for receiving escalations, and what is the SLA (expected response time)? How is this tracked?
7. How is the Teams integration authenticated and authorized—does each staff member have the same access to all Claims Operation guidance?
8. What feedback loop exists to improve documentation based on escalations? When a processor resolves an escalation, should it trigger a documentation update or new MD entry?
