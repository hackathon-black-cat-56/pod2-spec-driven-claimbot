# Claims chatbot capability

## Purpose
Enable claims processors to retrieve standardized claim processing guidance from Claims Operation documentation via natural language questions in Microsoft Teams, using retrieval-augmented generation (RAG) to minimize reliance on individual operator knowledge and reduce claim processing delays.

## ADDED Requirements

### Requirement: Document-backed guidance retrieval
The chatbot MUST retrieve answers only from Claims Operation MD files and MUST cite the source document and section. The chatbot MUST NOT generate guidance without a document source.

#### Scenario: Confident answer found in documentation
- GIVEN a claims processor asks "What documents do I need for a home damage claim?" in the claims chatbot in Teams
- WHEN the chatbot retrieves relevant guidance from the Claims Operation MD files with sufficient confidence
- THEN the chatbot returns the guidance with a clear citation to the source MD file and section

#### Scenario: Guidance not found in documentation
- GIVEN a claims processor asks "Can I process a claim for cyberattack damages?" in the claims chatbot in Teams
- WHEN the chatbot cannot find sufficient guidance in the Claims Operation MD files
- THEN the chatbot returns "I don't have guidance on this. Please bring this back to [escalation point] for further processing."

#### Scenario: Out-of-domain question
- GIVEN a claims processor asks "Tell me a joke about insurance." in the claims chatbot in Teams
- WHEN the chatbot cannot confidently identify it as claim processing guidance
- THEN the chatbot returns "I don't have guidance on this. Please bring this back to [escalation point] for further processing."

### Requirement: Teams integration
The chatbot MUST operate within Microsoft Teams. Claims processors MUST NOT be required to switch applications or use external systems to access claim processing guidance.

#### Scenario: Processor interacts in Teams
- GIVEN a claims processor has access to Microsoft Teams
- WHEN they ask a claim processing question in the claims chatbot channel
- THEN the chatbot responds directly in Teams with no requirement to open external tools or websites

### Requirement: Vector database backed by Claims Operation MD files
The chatbot MUST use a vector database populated by chunking, indexing, and vectorizing Claims Operation MD files. The retrieval mechanism MUST be semantic (RAG).

#### Scenario: Documentation ingestion
- GIVEN Claims Operation MD files are provided to the system
- WHEN the system processes them for ingestion
- THEN the files are chunked, indexed, and vectorized into the vector database for semantic retrieval

### Requirement: Never guess or hallucinate
The chatbot MUST refuse to answer when in doubt. It MUST NOT guess, infer beyond the documentation, or provide unsupported answers.

#### Scenario: Low-confidence or missing answer
- GIVEN a claims processor asks a question that the chatbot cannot answer with high confidence OR for which no relevant documentation exists
- WHEN the chatbot evaluates the question
- THEN the chatbot escalates by returning "I don't have guidance on this. Please bring this back to [escalation point] for further processing." rather than guessing or generating an unsupported answer

### Requirement: Sensitive-data protection
The chatbot MUST NOT include real claim data, personally identifiable information (PII), or confidential procedures in responses, logs, or error messages. All test and example data MUST be synthetic.

#### Scenario: Synthetic data only
- GIVEN a chatbot in development or testing
- WHEN processing requests or generating examples
- THEN all test data and training materials use synthetic data only; never real claims, members, or procedures

### Requirement: Audit trail and traceability
The chatbot MUST maintain a clear audit trail of which Claims Operation documentation was consulted for each processor question.

#### Scenario: Processor can trace guidance to source
- GIVEN a claims processor receives guidance from the chatbot about claim processing procedures
- WHEN they need to verify or audit the decision
- THEN they can clearly identify which Claims Operation MD file and section was consulted

