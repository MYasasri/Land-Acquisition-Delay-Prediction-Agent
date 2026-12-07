# 🏛️ SIH26017 – Land Acquisition Delay Prediction Agent

### Smart India Hackathon 2026 | Problem Statement: SIH26017

An AI-powered multi-agent system that predicts potential land-acquisition delays, analyses supporting evidence, retrieves historical case information and recommends proactive administrative interventions.

---

## 📌 1. Project Overview

Land acquisition is a complex administrative process involving ownership verification, identification of legal heirs, land surveys, boundary verification, compensation valuation, environmental clearances and regulatory compliance.

Delays in any of these stages can affect infrastructure development projects, increase administrative workload and create coordination challenges among government departments.

The **Land Acquisition Delay Prediction Agent (SIH26017)** aims to address these challenges through an intelligent, multi-agent predictive system.

The system analyses acquisition case information, estimates delay risk using Machine Learning, retrieves relevant procedural information using Retrieval-Augmented Generation (RAG), learns from previously processed cases through historical memory and generates actionable intervention recommendations.

Instead of functioning as a conventional chatbot, the solution uses specialised agents coordinated through a central orchestration workflow.

### 🎯 Project Objectives

- Predict potential land-acquisition delays using Machine Learning.
- Identify critical factors contributing to acquisition delays.
- Retrieve supporting information from a process knowledge base.
- Maintain historical case memory for future reference.
- Generate prioritised intervention recommendations.
- Assign suggested responsible departments and timelines.
- Validate generated outputs and identify unsupported claims.
- Maintain audit records and require human approval for consequential actions.

---

## 🏗️ 2. System Architecture

The system follows a multi-agent architecture consisting of specialised agents, supporting tools and a central Coordinator Agent.

### Architecture Workflow

```text
                  USER / GOVERNMENT OFFICER
                            |
                            v
                  CASE INPUT INTERFACE
                         (Gradio)
                            |
                            v
                  COORDINATOR AGENT
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
        PREDICTION       EVIDENCE       HISTORICAL
          AGENT          AGENT           MEMORY
              |             |             |
              v             v             v
        Random Forest   RAG Pipeline    SQLite
                         TF-IDF
                     Cosine Similarity
              |             |             |
              +-------------+-------------+
                            |
                            v
                 INTERVENTION PLANNING
                         AGENT
                            |
                            v
                    AUTOGEN + GROQ
                    LLM REASONING
                            |
                            v
                    VALIDATION AGENT
                            |
                            v
                   FINAL CASE REPORT
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
          Risk Report   Evidence Report  Action Plan
                            |
                            v
                     AUDIT LOGGING
                            |
                            v
                    HUMAN APPROVAL
```

### Core Components

| Component | Responsibility |
|---|---|
| Coordinator Agent | Controls workflow execution and delegates tasks |
| Prediction Agent | Estimates delay probability |
| Evidence Analysis Agent | Retrieves relevant supporting documents |
| Historical Memory | Stores and retrieves previous cases |
| Intervention Planning Agent | Generates administrative recommendations |
| Validation Agent | Checks inputs, evidence and output safety |
| AutoGen LLM Agents | Perform evidence reasoning, planning and reviewing |
| SQLite Database | Maintains case records and audit logs |
| Gradio Dashboard | Provides the interactive user interface |

---

## 🤖 3. Multi-Agent System

### 3.1 Coordinator Agent

The Coordinator Agent acts as the central controller of the system.

It manages the execution sequence and coordinates the specialist agents.

**Responsibilities:**
- Receive acquisition case details.
- Validate the submitted information.
- Invoke the Prediction Agent.
- Coordinate evidence retrieval.
- Retrieve similar historical cases.
- Invoke the Intervention Planning Agent.
- Execute validation.
- Compile and save the final case report.

**Implementation:** Python-based orchestration with asynchronous execution for LLM workflows.

### 3.2 Prediction Agent

The Prediction Agent estimates the probability of delay using a Random Forest classification model.

**Input Features:**

| Feature | Description |
|---|---|
| Days Elapsed | Number of days the acquisition process has been ongoing |
| Unmutated Heirs | Number of pending heir/mutation records |
| Boundary Overlap | Whether boundary overlap has been detected |
| Valuation Objections | Number of valuation objections |
| Forest Clearance Pending | Whether forest clearance is pending |

**Machine Learning Model:**
- Algorithm: Random Forest Classifier.
- Input: Five acquisition-related attributes.
- Output: Delay probability and risk category.
- Risk categories: LOW, MEDIUM and HIGH.

The model is trained on synthetic demonstration data.

The probability represents the model's estimated likelihood of the delayed class. It is not a validated government prediction.

### 3.3 Evidence Analysis Agent

The Evidence Analysis Agent uses Retrieval-Augmented Generation (RAG) to identify relevant procedural information.

**Workflow:**

1. Receive case information and relevant search context.
2. Search the available process knowledge base.
3. Convert documents into TF-IDF vectors.
4. Calculate cosine similarity.
5. Retrieve relevant document excerpts.
6. Pass retrieved evidence for LLM-based analysis.
7. Identify evidence gaps and unsupported legal conclusions.

**Technologies:**
- TF-IDF Vectorization.
- Cosine Similarity.
- Retrieval-Augmented Generation.
- AutoGen-based evidence reasoning.
- Groq LLM API.

The demonstration knowledge base contains sample process documents. Official legal and government sources must be incorporated before operational use.

### 3.4 Historical Memory Agent / Memory Component

The historical memory component uses SQLite to maintain previously processed acquisition cases.

**Stored Information:**
- Case ID.
- Case attributes.
- Prediction results.
- Retrieved evidence.
- Intervention recommendations.
- Validation results.
- Processing information.

**Memory Operations:**
- Save newly processed cases.
- Retrieve historical case records.
- Compare numerical case attributes.
- Identify similar previously processed cases.
- Provide historical context for intervention planning.

The current implementation uses a numerical similarity calculation to identify similar cases.

Historical memory supports contextual retrieval; it does not automatically retrain the prediction model.

### 3.5 Intervention Planning Agent

The Intervention Planning Agent converts identified acquisition risks into proposed administrative actions.

It considers:
- Current case attributes.
- Prediction results.
- Retrieved evidence.
- Similar historical cases.

**Example Recommendations:**

| Identified Issue | Recommended Action | Responsible Role |
|---|---|---|
| Pending heir records | Verify ownership and claimant documentation | Land Records / Legal Cell |
| Boundary overlap | Conduct authorised survey verification | Survey Officer |
| Valuation objections | Compile valuation documents and route objections for review | Valuation Officer |
| Prolonged processing | Prepare milestone chronology and escalate | Project Nodal Officer |
| Missing legal evidence | Obtain authoritative statutory guidance | Legal Advisor |

The Python planning logic generates initial rule-based recommendations. An LLM-based planning component can expand and explain the recommendations.

Suggested timelines are demonstration recommendations, not statutory deadlines.

### 3.6 Validation Agent

The Validation Agent performs basic quality and safety checks before the final report is presented.

**Validation Checks:**

1. Input schema validation.
2. Evidence source availability.
3. Detection of predefined unsupported absolute claims.
4. Human approval requirement.

An additional LLM reviewer analyses the report for:
- Unsupported prediction claims.
- Insufficient evidence.
- Missing statutory references.
- Unverified legal conclusions.
- Unsafe or misleading recommendations.

The current heuristic and LLM checks do not constitute a complete factual hallucination detector.

---

## 🧠 4. LLM Integration – AutoGen and Groq

The system integrates AutoGen with the Groq API to support LLM-based reasoning.

**Model Configuration:**

- Framework: Microsoft AutoGen.
- Model: `openai/gpt-oss-20b`.
- Inference Provider: Groq.
- API Endpoint: `https://api.groq.com/openai/v1`.

### LLM Specialist Agents

| Agent | Responsibility |
|---|---|
| EvidenceReasoner | Analyses retrieved documents and identifies evidence gaps |
| InterventionPlanner | Expands initial intervention recommendations |
| OutputReviewer | Reviews outputs for unsupported claims and safety concerns |

Each agent receives role-specific instructions through system prompts.

The Python Coordinator controls the overall workflow and invokes the LLM reasoning components.

### Graceful Failure Handling

If the LLM service is unavailable, the deterministic Python workflow can continue with its available prediction, retrieval, planning and validation functionality.

---

## 🔄 5. Complete System Workflow

The application processes a case through the following stages:

**Step 1 – Case Registration**

The user enters acquisition-related details through the Gradio interface.

**Step 2 – Input Validation**

The system validates data types, permitted ranges and required fields.

**Step 3 – Delay Prediction**

The Prediction Agent processes the case using the Random Forest model.

**Step 4 – Evidence Retrieval**

The Evidence Analysis Agent retrieves relevant information from the knowledge base using TF-IDF and cosine similarity.

**Step 5 – Historical Memory Retrieval**

The system retrieves similar previously processed cases from SQLite.

**Step 6 – Intervention Planning**

The Intervention Planning Agent generates prioritised recommendations and suggested timelines.

**Step 7 – LLM Reasoning**

AutoGen agents analyse evidence, expand recommendations and review the generated report.

**Step 8 – Validation**

The Validation Agent performs technical checks and the LLM reviewer identifies substantive limitations.

**Step 9 – Report Generation**

The system generates a structured case assessment.

**Step 10 – Database Storage**

The processed case and associated audit information are stored in SQLite.

**Step 11 – Human Review**

The final recommendations are presented for authorised human review. The system does not independently execute consequential administrative or legal decisions.

---

## 🖥️ 6. Dashboard Features

The application uses Gradio to provide an interactive dashboard.

### Case Input Interface

Users can enter:

- Days elapsed.
- Pending heir/mutation records.
- Boundary overlap status.
- Number of valuation objections.
- Forest clearance status.
- Additional case notes.

### Case Assessment Dashboard

The generated report contains the following sections:

**1. Case Overview**
- Unique Case ID.
- Processing status.
- Creation timestamp.
- Model status.

**2. Delay Risk Assessment**
- Estimated delay probability.
- Risk classification.
- Input factors.
- Prediction explanation.

**3. Intervention Plan**
- Recommended actions.
- Priority levels.
- Responsible roles.
- Suggested timelines.
- Historical case memory.

**4. Evidence Analysis**
- Retrieved source documents.
- Retrieval similarity scores.
- Supporting excerpts.

**5. Validation Results**
- Input validation status.
- Evidence source checks.
- Unsupported claim checks.
- Human approval requirements.

**6. Agent Reasoning Notes**
- Evidence-based assessment.
- Detailed intervention planning.
- Validation reviewer findings.
- Corrected safe summary.

---

## 🗄️ 7. Database and Audit Logging

SQLite is used for persistent case storage and system activity tracking.

### Case Management

The database maintains information associated with each processed case, including:

- Case details.
- Prediction output.
- Evidence retrieval results.
- Intervention plan.
- Validation results.

### Audit Logging

The audit log records system operations performed during case processing.

Example activities:

| Actor | Recorded Activity |
|---|---|
| Coordinator Agent | Case processing initiated |
| Prediction Agent | Risk assessment completed |
| Evidence Agent | Supporting documents retrieved |
| Memory Component | Historical records retrieved |
| Intervention Agent | Recommendations generated |
| Validation Agent | Validation completed |
| Case Management | Case saved |

This provides traceability and supports system monitoring.

---

## 🛠️ 8. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| ML Algorithm | Random Forest |
| LLM Framework | Microsoft AutoGen |
| LLM Provider | Groq |
| LLM Model | GPT-OSS-20B |
| Retrieval | TF-IDF |
| Similarity Measurement | Cosine Similarity |
| AI Architecture | Multi-Agent System |
| Knowledge Retrieval | RAG |
| Database | SQLite |
| User Interface | Gradio |
| Data Processing | Pandas, NumPy |
| Workflow Execution | Python Asyncio |

---

## 📂 9. Project Structure

The logical project organisation is:

```text
SIH26017-Land-Acquisition-Agent/
│
├── data/
│   ├── synthetic_training_data
│   └── process_knowledge_base/
│
├── agents/
│   ├── coordinator_agent
│   ├── prediction_agent
│   ├── evidence_analysis_agent
│   ├── intervention_planning_agent
│   └── validation_agent
│
├── memory/
│   └── sqlite_case_database
│
├── models/
│   └── random_forest_model
│
├── rag/
│   ├── document_processing
│   └── evidence_retrieval
│
├── dashboard/
│   └── gradio_interface
│
├── monitoring/
│   └── audit_logging
│
├── notebooks/
│   └── project_implementation.ipynb
│
├── requirements.txt
├── .env.example
└── README.md
```

*Note: This is a recommended logical structure. Actual filenames and directories should be adjusted to match the submitted implementation.*

---

## ⚙️ 10. Installation and Setup

### Prerequisites

- Python 3.10 or compatible version supported by the selected AutoGen packages.
- Google Colab or a local Python environment.
- Groq API key.
- Internet connection for LLM API access.

### Step 1 – Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd SIH26017-Land-Acquisition-Agent
```

### Step 2 – Install Dependencies

```bash
pip install pandas numpy scikit-learn
pip install gradio
pip install autogen-agentchat autogen-ext[openai]
```

Install any additional packages required by your implementation.

### Step 3 – Configure Groq API Key

Create an environment variable:

```bash
GROQ_API_KEY=your_groq_api_key
```

For Google Colab, store the key in Colab Secrets and retrieve it securely.

```python
from google.colab import userdata

GROQ_API_KEY = userdata.get("Groq_API")
```

Never upload API keys or credentials to GitHub.

### Step 4 – Execute the Application

Open the project notebook in Google Colab.

Run the installation, configuration, model training, database initialisation and application cells in order.

Launch the Gradio interface using the application launch cell.

*The exact launch command depends on the notebook's implementation.*

---

## 📊 11. Example Case Demonstration

The following example illustrates a demonstration case processed by the system.

### Input Case

| Attribute | Value |
|---|---:|
| Days elapsed | 295 |
| Pending heir records | 4 |
| Boundary overlap | Yes |
| Valuation objections | 2 |
| Forest clearance pending | No |

### Prediction Output

```text
Case Status: REVIEW REQUIRED

Model: Synthetic Demonstration Model

Estimated Delay Probability: 71.2%

Risk Category: HIGH
```

### Generated Intervention Recommendations

1. Verify recorded ownership and pending heir documentation.
2. Request authorised boundary and survey verification.
3. Compile valuation objections and route them for review.
4. Prepare a dated chronology and escalate pending milestones.

### Evidence Analysis

The system retrieves a sample process checklist containing ownership verification, heir identification, objection recording and boundary verification steps.

The document is explicitly identified as a demonstration checklist rather than an authoritative statutory procedure.

### Validation Outcome

The system checks the input schema, evidence availability, unsupported absolute claims and human approval requirements.

The LLM reviewer additionally identifies the limitations of the synthetic model and the lack of official statutory evidence.

**Important:** The 71.2% score is an illustrative synthetic-model output. It is not a validated real-world probability or legal determination.

---

## 🛡️ 12. Responsible AI and Security

The project incorporates several responsible AI considerations:

- Human approval before consequential administrative actions.
- Disclosure of synthetic training data limitations.
- Identification of insufficient or non-authoritative evidence.
- Avoidance of unsupported legal conclusions.
- Audit logging for traceability.
- Protection of API credentials through secret management.
- Avoidance of unnecessary personal or sensitive information in case notes.

### Current Security Limitations

The prototype does not yet implement a complete production security architecture.

Future implementation should include authentication, role-based access control, encryption, prompt injection protection, secure API management and deployment monitoring.

---

## ⚠️ 13. Current Limitations

1. The Random Forest model uses synthetic demonstration data rather than verified historical government acquisition records.
2. The probability estimates are not validated against real-world outcomes.
3. The knowledge base contains demonstration process documents rather than a complete collection of authoritative legal sources.
4. TF-IDF retrieval may not understand deeper semantic relationships between documents and case queries.
5. Historical memory uses basic numerical similarity rather than outcome-based learning.
6. The rule-based and LLM-generated intervention plans require reconciliation into one final approved plan.
7. Hallucination detection is heuristic and LLM-assisted, not a formal guarantee of factual correctness.
8. Production-level authentication, authorization and encryption remain future requirements.

---

## 🚀 14. Future Enhancements

The proposed enhancements include:

- Integration of verified historical land-acquisition datasets.
- Training and evaluation using actual acquisition delay outcomes.
- Semantic document retrieval using embedding models.
- Integration of authoritative government statutes, regulations and notifications.
- Improved historical case similarity using weighted features.
- Outcome-based intervention effectiveness analysis.
- Unified intervention planning and validation.
- Advanced hallucination detection and source-grounded verification.
- Real-time case management and notification integration.
- Role-based dashboards for different government departments.
- Secure cloud deployment and monitoring.
- Integration with Microsoft Azure AI Foundry and enterprise AI services.

---

## 🎓 15. Course Outcome Mapping

The project demonstrates concepts from CSE476 – Agentic AI and Intelligent Automation.

| Course Outcome | Project Implementation |
|---|---|
| CO1 | Intelligent agent architecture and agent design |
| CO2 | Reasoning, planning, memory and tool usage |
| CO3 | Python, AutoGen and LLM-based agent development |
| CO4 | Multi-agent collaboration and workflow orchestration |
| CO5 | Testing, validation, monitoring and hallucination detection |
| CO6 | Responsible AI, human oversight, auditing and governance |

### Syllabus Unit Mapping

- **Unit I:** Foundations of AI Agents and Agent Architectures.
- **Unit II:** Intelligent Workflows, Tool Calling and Orchestration.
- **Unit III:** Python, AutoGen, Asynchronous Workflows, Memory and RAG.
- **Unit IV:** Multi-Agent Collaboration and Planner-Executor Architecture.
- **Unit V:** Testing, Monitoring, Validation and Deployment.
- **Unit VI:** Responsible AI, Security and Enterprise Governance.

---



## 📌 17. Conclusion

The Land Acquisition Delay Prediction Agent demonstrates how Machine Learning, Retrieval-Augmented Generation, historical memory and collaborative AI agents can be combined to support proactive administrative decision-making.

By identifying potential delay risks, retrieving relevant process information, analysing historical cases and recommending targeted interventions, the system aims to improve case visibility, administrative coordination and early risk management.

The solution is designed as a human-supervised decision-support prototype, where AI assists administrative officers rather than replacing legal authorities or government decision-makers.

**SIH 2026 | SIH26017 | Group 10**

---
