## Why
<!-- The problem, who it hurts and why it matters now. At least 50 characters. -->
The current claim processing depends heavily on human knowledge. It depends on subject matter experts availability which may delay overall claim processing time. As a result, our members wait for a long time for a claim to be processed.

## What Changes
<!-- The behaviors this change adds, as short bullets. -->
We will ingest Claims Operation MD files, chunk them, index them, and vectorize them into a vector database. Claims processors will interact with a chatbot deployed in Microsoft Teams that uses RAG (Retrieval-Augmented Generation) to retrieve relevant claim processing guidance. With a standardized database that contains details around how to process claims, processors can ask natural language questions and easily retrieve claim processing guidance directly from the source documentation. This standardizes claim processing knowledge across the team instead of relying on individual human expertise.

## Non-goals
<!-- What this change deliberately does not do. -->
This solution guides claims processors on how to process a claim with supporting information from the Claims Operation documentation. It does not automatically process a claim. When the chatbot cannot find sufficient guidance in the documentation, it escalates to a claim processor or subject matter expert for further processing; it does not guess or hallucinate answers.