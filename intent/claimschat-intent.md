# Intent brief: Claims chatbot with RAG augmentation in Microsoft Teams

**Product owner**: Product owner, Claims Operations  |  **Engineering lead**: Engineering lead, AI/RAG Platform  |  **Date**: 2026-12-01

> Option A. Product owner leads. This brief explains the problem, not the solution. Nobody has written a rule
> for it yet: your proposal and spec decide what the system does, and your open questions say what is still
> unknown.

## 1. Problem and outcome

- **Problem**: Staff handling claims need fast, accurate access to procedures in HTML Claim operation documents. Currently, claims operations depend heavily on individual claims operator knowledge, which is inconsistent across the team. Manual searching is slow and error-prone; different staff apply procedures differently and may lack awareness of standardized processes. A chatbot integrated into Microsoft Teams could answer procedure questions in real time using the actual procedure documents as the authoritative source, helping standardize claim operation knowledge across all staff.
- **Outcome**: Staff ask the claims chatbot questions within Teams, receive accurate procedure guidance backed by the actual HTML documents, and have a clear audit trail of which procedure was consulted for each claim decision.
- **Not decided yet**: which HTML documents are included, how retrieval quality is validated, what happens when the chatbot cannot find a relevant procedure, the confidence threshold for answers, and how answers are cited/linked back to source procedures.

## 2. Constraints

- Retrieve answers only from HTML Claim operation procedure documents; never generate guidance without a document source.
- Operate within Microsoft Teams; do not require staff to switch applications.
- Use a vector database for semantic retrieval (RAG: Retrieval-Augmented Generation).
- Do not assume all procedures are covered or complete in the source documents.
- Every answer must be traceable to the source procedure document and section.
- Synthetic data only. Never use real claim data, personally identifiable information, or confidential procedures.

## 3. Synthetic examples

| Interaction | Query | Expected behavior |
| --- | --- | --- |
| Claims-Chat-20261201-001 | "What documents do I need for a home damage claim?" | Chatbot retrieves relevant procedure from HTML docs, cites the section, and provides the answer in Teams. |
| Claims-Chat-20261201-002 | "How long should claim approval take?" | Chatbot retrieves procedure with timelines, cites source document and section number. |
| Claims-Chat-20261201-003 | "What is the process for handling fraudulent claims?" | Chatbot retrieves relevant procedure or returns "I cannot find a specific procedure for this. Please contact your supervisor." |
| Claims-Chat-20261201-004 | "Tell me a joke about insurance." | Chatbot declines to answer; this falls outside claim procedures. Returns "I can only help with claim operation procedures." |

## 4. Open questions

1. Which specific HTML Claim operation procedure documents are included in the vector database, and how is completeness validated?
2. What is the retrieval confidence threshold, and what does the chatbot do when confidence is below threshold?
3. How is an answer formatted and cited? (What level of detail from the source document is shown to staff?)
4. What happens when the chatbot's retrieval returns multiple candidate procedures? Does it rank them or ask for clarification?
5. How is the vector database updated when procedures change or new HTML documents are added?
6. What guardrails prevent the chatbot from generating answers that are not in the source documents (hallucination prevention)?
7. How is the Teams integration authenticated and authorized—does each staff member have the same access to procedures?
