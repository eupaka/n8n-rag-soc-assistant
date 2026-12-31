**RAG-Powered Tier-1 SOC Incident Response Assistant (n8n + Google Gemini)**


A Retrieval-Augmented Generation (RAG) security assistant built in n8n using Google Gemini (gemini-3.5-flash-lite + text-embedding-004), Google Drive, and n8n's Simple Vector Store. This workflow ingests internal Incident Response (IR) playbooks, converts them into vector embeddings, and enables Tier-1 SOC analysts to query containment, verification, and escalation procedures through a conversational chat interface—strictly grounded in approved documentation to prevent AI hallucinations.

 **Problem Statement**

During active security incidents, Tier-1 analysts need immediate, accurate guidance on severity classification, containment steps, and escalation SLAs without digging through static PDFs—and without risking hallucinated advice from ungrounded general-purpose LLMs. This RAG pipeline retrieves exact SOP rules from internal documentation before generating responses.

**Workflow Architecture**

<img width="372" height="451" alt="image" src="https://github.com/user-attachments/assets/a5e65ccd-c0ff-4bb3-bd91-0454d47c4e0a" />

**Dual-Pipeline Design**

**1. Knowledge Ingestion Pipeline (Top Flow):**

	• Trigger & Source (Manual Trigger + Google Drive): Fetches the approved IR RAG Playbook PDF from Google Drive.
  
	• Document Processing (Default Data Loader + Recursive Character Text Splitter): Parses binary PDF content and splits text into overlapping chunks (Chunk Size: 500, Chunk Overlap: 50) to preserve semantic context across boundaries.
  
	• Vectorization & Storage (Simple Vector Store + Embeddings Google Gemini): Converts text chunks into vector embeddings and stores them in memory under the soc_playbook namespace.
  
2. **Conversational RAG Query Pipeline (Bottom Flow**):

	• Chat Interface (When chat message received): Captures real-time analyst queries via n8n's webchat trigger.
  
	• Orchestration & Memory (AI Agent + Simple Memory): Maintains conversational context across follow-up questions while enforcing strict system prompt guardrails.
  
	• Semantic Retrieval Tool (Simple Vector Store in Retrieve Documents Mode): Queries soc_playbook (Limit: 4) using matching Gemini embeddings whenever an analyst asks a procedural question.


**Step-by-Step Implementation**

**Step 1: Document Ingestion & Chunking**

Downloaded the internal SOC Incident Response Playbook (SOP-2026) from Google Drive and configured the Default Data Loader in Custom text-splitting mode with a Recursive Character Text Splitter (500 chunk size / 50 overlap) before inserting embeddings into Simple Vector Store (soc_playbook).
<img width="1364" height="1112" alt="image" src="https://github.com/user-attachments/assets/639c6547-7a79-4aec-a7da-3411720439a3" />

<img width="1455" height="648" alt="image" src="https://github.com/user-attachments/assets/44f8ad52-7b02-440f-bdc1-dc2131509baa" />

<img width="1204" height="351" alt="image" src="https://github.com/user-attachments/assets/b16300e5-0e9f-48c7-a48a-91a9f6a92a33" />

<img width="1204" height="416" alt="image" src="https://github.com/user-attachments/assets/cc46904e-4ae1-49a2-a16c-65a9d5ecc307" />

<img width="681" height="563" alt="image" src="https://github.com/user-attachments/assets/88ad9399-f14f-4458-97cc-809cfd561b1e" />

Run Ingestion: Click Execute step on the Simple Vector Store node—you will see your playbook split into chunks and saved into memory!
<img width="1855" height="875" alt="image" src="https://github.com/user-attachments/assets/af743ad5-b401-44dc-a15c-de3f1a21f061" />


**Step 2: AI Agent, Memory & Vector Retrieval Tooling**

Configured the AI Agent node with Google Gemini Chat Model (gemini-3.5-flash-lite), Simple Memory for multi-turn context, and the Simple Vector Store retrieval tool (soc_playbook_search) paired with Embeddings Google Gemini.

<img width="270" height="149" alt="image" src="https://github.com/user-attachments/assets/ea0092e7-0c9d-4a92-8694-afa49a345eef" />


**Step 3: Grounded Retrieval Validation & Hallucination Testing**

Tested the assistant against real incident scenarios (e.g., executive phishing credential compromise)—confirming it accurately retrieves severity (High), Active Directory/OAuth/SEG containment actions, and the 15-minute Tier-2 escalation SLA—as well as out-of-scope queries to verify it refuses to hallucinate undocumented policies.

<img width="950" height="911" alt="image" src="https://github.com/user-attachments/assets/9277bfcf-81f7-4fb0-9ddd-c3d1e133a0ac" />

**Engineering & Troubleshooting Lessons**

• Embedding Parity: Both the document ingestion node and the retrieval tool must use the exact same embedding model (text-embedding-004) and Memory Key (soc_playbook) so vector similarity searches align properly.

• Model Lifecycle Management: Updated the chat sub-node to gemini-3.5-flash-lite after deprecations on legacy 2.5-flash endpoints caused 404 Not Found errors.

• Anti-Hallucination Guardrails: Constrained the AI Agent system prompt to cite playbook severity and steps exclusively from retrieved chunks and explicitly refuse undocumented scenarios.
<img width="950" height="911" alt="image" src="https://github.com/user-attachments/assets/9afa0078-5357-4dd7-a790-da9417d272f6" />



**How to Use This Workflow**
1. Download rag-soc-assistant.json from this repository.

2. Open n8n, create a new workflow, click the top-right menu (...), and select Import from File.

3. Connect your Google Drive (OAuth2) and Google Gemini (Google AI Studio API Key) credentials.

4. Upload your own SOC Playbook PDF/Doc to Google Drive, select it in the Google Drive node, and execute the top ingestion flow once to populate the vector store.

5. Click Open Chat at the bottom of the canvas and query your playbook!

**Security & Privacy Practices Applied**
• Grounded Knowledge Retrieval (RAG): Mitigates LLM hallucination risks in high-stakes incident response by anchoring answers to approved internal SOPs.

• Credential Hygiene: Removed OAuth tokens and Google AI Studio keys prior to exporting the workflow .json.
