# Decision Compass — Technical Project Report

| Project detail | Description |
| --- | --- |
| Hackathon track | DEC-03 — Economic and Financial Analysis for Policymakers |
| Proposed pilot | Wheat-price analysis and illustrative import-cost scenarios |
| Languages | Arabic and English |
| Architecture | Retrieval-Augmented Generation, structured data analysis, and report generation |
| Status | Proposed design; technology choices require validation |

## Contents

- [1. Project Overview](#1-project-overview)
- [2. Data Sources and Availability](#2-data-sources-and-availability)
- [3. Data Ingestion and Preparation](#3-data-ingestion-and-preparation)
- [4. Document Indexing and Embeddings](#4-document-indexing-and-embeddings)
- [5. Retrieval-Augmented Generation](#5-retrieval-augmented-generation)
- [6. Numerical Analysis and Scenarios](#6-numerical-analysis-and-scenarios)
- [7. Language Model and Report Generation](#7-language-model-and-report-generation)
- [8. Application Architecture and Interface](#8-application-architecture-and-interface)
- [9. Evaluation and Quality Control](#9-evaluation-and-quality-control)
- [10. Deployment and Maintenance](#10-deployment-and-maintenance)
- [11. Optional Product Extensions](#11-optional-product-extensions)
- [12. Implementation Sequence and Deliverables](#12-implementation-sequence-and-deliverables)

## 1. Project Overview

Decision Compass is a proposed bilingual application that supports economic research and financial analysis within the Egyptian Ministry of Finance. It combines document retrieval, structured data analysis, scenario calculations, and language-model generation to produce reports supported by verifiable evidence.

The proposed pilot focuses on **wheat-price developments and illustrative import-cost scenarios**. This provides a defined scope for demonstrating the complete workflow before extending the application to other commodities, interest rates, or debt indicators.

### Expected Capabilities

- Answer questions in Arabic and English using relevant source documents.
- Compare historical information with recent developments.
- Calculate numerical changes and display interactive charts.
- Explore scenarios using explicit assumptions.
- Generate reports with supporting references.
- Allow analysts to edit reports and regenerate individual sections while preserving other content.

The final interface will include a question panel, interactive charts, scenario inputs, source documents, and a report editor.

These functions align with the track's requirements for bilingual reports, dashboards, historical comparisons, scenarios, and editable outputs. See the [official DEC-03 brief](https://impacthackathon.itida.gov.eg/tracks/DEC-03).

### Example Request

> Compare wheat prices across two selected periods, explain the changes using available reports, and calculate an illustrative import-cost scenario.

### Main Components

| Component | Purpose |
| --- | --- |
| RAG | Retrieve relevant evidence and provide it to the language model |
| Embedding model | Convert questions and passages into vectors representing their meaning |
| Vector index | Search document vectors efficiently |
| Reranker | Reorder candidate passages according to relevance to the question |
| LLM | Interpret requests and generate explanations using supplied evidence |
| Calculation tools | Execute tested numerical comparisons and scenario calculations |
| Database | Store observations, source metadata, assumptions, and reports |
| User interface | Allow analysts to ask questions, inspect evidence, adjust assumptions, and edit outputs |

## 2. Data Sources and Availability

The application requires two complementary data collections:

1. **Documents:** economic reports, market commentary, and policy publications used as evidence.
2. **Structured data:** prices, dates, quantities, and exchange rates used for calculations.

| Source | Available Material | Intended Use |
| --- | --- | --- |
| [World Bank Pink Sheet](https://www.worldbank.org/en/research/commodity-markets) | Historical commodity-price spreadsheets | Wheat-price trends and period comparisons |
| [AMIS Market Monitor](https://www.amis-outlook.org/market-monitor) | Agricultural market reports | Evidence explaining market developments |
| [USDA WASDE](https://esmis.nal.usda.gov/publication/world-agricultural-supply-and-demand-estimates) | Supply-and-use forecasts and historical releases | Production, consumption, trade, and stock context |
| Egyptian Ministry of Finance publications | Public fiscal reports and indicators | Egyptian fiscal context where relevant information is available |

The project will collect and prepare public sources directly. The published challenge does not confirm provision of a ready-made dataset or access to internal ministry records. Data access conditions and reuse permissions will be checked before ingestion.

The initial collection will target approximately **10–20 relevant reports and one consistent historical wheat-price series**. This is a proposed development scope, not an official competition requirement.

Benchmark prices will remain distinct from actual Egyptian procurement prices. Actual quantities, exchange rates, or contract terms that are unavailable will be treated as missing information or clearly labelled user assumptions.

## 3. Data Ingestion and Preparation

Documents and numerical datasets will follow separate preparation pipelines.

### Document Pipeline

1. Download the document and record its source and usage conditions.
2. Preserve the original file.
3. Extract text and tables.
4. Apply optical character recognition when pages are scanned images.
5. Inspect extraction quality, particularly Arabic text and numerical tables.
6. Attach source metadata to the extracted content.

**pdfplumber** will provide initial extraction support for text-based PDFs. Scanned documents require a separate OCR step. See the [pdfplumber documentation](https://github.com/jsvine/pdfplumber).

### Metadata and Numerical Schema

| Document Metadata | Numerical-Data Fields |
| --- | --- |
| Document ID and title | Series ID and indicator definition |
| Publisher and source URL | Observation date |
| Publication and retrieval dates | Value, unit, and currency |
| Language and page reference | Commodity type or price benchmark |
| Document version | Release date and source ID |
| Content checksum | Actual, estimated, or forecast status |

Publication dates will be stored separately from observation dates. Historical releases will be retained so that revised forecasts can be distinguished from information available at an earlier date.

Numerical preparation will address:

- Missing values and duplicate records.
- Date formats and reporting frequencies.
- Currencies and units of measurement.
- Commodity definitions and price benchmarks.
- Differences between observations, estimates, and forecasts.

Different wheat varieties or price benchmarks will not be combined without an explicit justification.

## 4. Document Indexing and Embeddings

Extracted text will be divided into meaningful passages, or **chunks**, while preserving headings, page references, and relevant context.

Initial experiments will use approximately **400–700 tokens per chunk**, with limited overlap. Tables will retain their headings, units, and explanatory notes. Chunk size will be adjusted according to retrieval performance.

### Embedding Model

**`BAAI/bge-m3`** is the proposed embedding model. It converts passages and questions into numerical vectors used for semantic search. Its multilingual design supports evaluation of Arabic and English retrieval, including Arabic questions against English documents.

See the [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3).

```text
Document → Extracted text → Chunks → Embedding model → Vectors
```

### Storage Design

| Storage Component | Responsibility |
| --- | --- |
| Original-file storage | Preserve source documents and spreadsheets |
| SQLite | Store text, metadata, numerical observations, reports, and assumptions |
| FAISS | Search document embeddings by semantic similarity |

FAISS provides vector similarity search; source metadata and document content will remain in SQLite. See the [FAISS documentation](https://github.com/facebookresearch/faiss).

**Indexing documents does not train or modify the language model.**

## 5. Retrieval-Augmented Generation

Retrieval-Augmented Generation supplies relevant evidence to the language model before it generates an answer.

### Request Processing

The request handler will identify:

- Topic and requested task.
- Selected periods or historical cutoff date.
- Output language.
- Required numerical operations.
- Missing essential inputs.

Missing essential inputs will trigger a clarification request.

### Hybrid Retrieval

Retrieval will combine:

- **Semantic search:** passages related to the meaning of the question.
- **Keyword search:** exact terms, names, and identifiers, using a method such as BM25.
- **Metadata filtering:** publication date, topic, language, and source restrictions.

### Reranking

**`BAAI/bge-reranker-v2-m3`** is the proposed reranker. It scores candidate passages against the question and improves their ordering.

Initial experiments will retrieve approximately 20 candidates and select a smaller evidence set within the generation model's context budget. These values will be tuned through testing.

A reranker score measures relevance; it is not a probability that a claim is true. See the [reranker model card](https://huggingface.co/BAAI/bge-reranker-v2-m3).

### Historical Comparisons

Comparison requests will retrieve evidence for both periods explicitly. Historical analysis will exclude material published after the selected “as of” date.

## 6. Numerical Analysis and Scenarios

Calculations will operate on structured data through predefined Python functions.

| Function | Purpose |
| --- | --- |
| Retrieve a time series | Obtain observations for a selected indicator and period |
| Compare periods | Calculate absolute and percentage differences |
| Calculate averages | Compare monthly, quarterly, or annual values where appropriate |
| Evaluate a scenario | Recalculate results using explicit assumptions |
| Prepare chart data | Produce consistent datasets for visualization |

Pandas and NumPy will support data manipulation and calculations. Plotly will provide interactive charts.

### Example Calculations

```text
Percentage change = ((new value − old value) / old value) × 100
```

```text
Illustrative cost in EGP =
quantity in tonnes × price in USD per tonne × exchange rate in EGP per USD
```

Functions will validate units, periods, missing values, and assumptions, including invalid operations such as percentage changes from a zero baseline.

Scenario results will display their assumptions. They will not be presented as actual fiscal expenditure without the required procurement, contractual, timing, and policy information.

The application will validate function arguments and execute approved calculations. The language model will receive the resulting values for explanation rather than perform the underlying arithmetic. The initial implementation will not depend on unrestricted model-generated Python or SQL.

## 7. Language Model and Report Generation

**`Qwen/Qwen3-8B`** is the proposed initial generation model, with **Ollama** as a candidate local runtime. Final selection will depend on Arabic and English quality, evidence adherence, latency, and available hardware.

See the [Qwen3-8B model card](https://huggingface.co/Qwen/Qwen3-8B).

### Generation Inputs

```text
User question
+ Retrieved passages and source IDs
+ Validated calculation results
+ Explicit assumptions
+ Required report structure
```

Reports will distinguish:

- Observed facts.
- Calculated results.
- User assumptions.
- Evidence-supported interpretations.
- Information gaps.

### Report Structure

1. Executive summary.
2. Recent developments and historical comparison.
3. Numerical findings and charts.
4. Potential implications for Egypt.
5. Scenario results and assumptions.
6. Risks, opportunities, and missing information.
7. Analytical alternatives and references.

References will be constructed from stored source records. The model will use supplied source IDs rather than generate unverified URLs or page numbers.

### Model Adaptation

The initial implementation will use a pretrained model without fine-tuning. Fine-tuning will be considered only if evaluation identifies a specific limitation that improvements to retrieval, data preparation, or prompting do not resolve.

## 8. Application Architecture and Interface

The system will use a controlled workflow connecting retrieval, calculations, generation, and validation.

```mermaid
flowchart TD
    A[Reports and publications] --> B[Extraction and chunking]
    B --> C[Embeddings and search index]
    D[Numerical datasets] --> E[Cleaning and structured storage]
    F[User question and selected period] --> G[Request handler]
    G --> H[Evidence retrieval and reranking]
    C --> H
    G --> I[Validated calculation functions]
    E --> I
    H --> J[Report generation]
    I --> J
    J --> K[Validation]
    K --> L[Editable report, charts, and references]
```

### User Interface

**Streamlit** is the proposed prototype interface, with Plotly charts. See the [Streamlit chart documentation](https://docs.streamlit.io/develop/api-reference/charts/st.plotly_chart).

| Interface Area | Analyst Activity |
| --- | --- |
| Question panel | Enter a question, select periods, and choose an output language |
| Evidence panel | Inspect passages and open original source documents |
| Dashboard | Explore trends and comparison charts |
| Scenario panel | Adjust assumptions and recalculate results |
| Report editor | Edit sections, add notes, and regenerate selected content |

### Editing and Versioning

Report sections will have stable identifiers and separate stored content. Regeneration will update only the selected section.

Version history will preserve:

- Previous report text and manual edits.
- Source and numerical-data snapshots.
- Scenario assumptions.
- Model and workflow configuration used for generation.

Factual changes introduced during editing will require reference checks before the report is marked ready.

## 9. Evaluation and Quality Control

An initial reference set of approximately **30–50 questions** will cover bilingual retrieval, numerical comparisons, historical questions, scenarios, and unavailable information.

| Evaluation Area | Assessment |
| --- | --- |
| Extraction | Accuracy of text, tables, numbers, and page references |
| Retrieval | Presence and ranking of relevant evidence |
| Calculations | Agreement with independently verified results |
| Citations | Whether cited passages support associated claims |
| Historical validity | Use of evidence available at the requested date |
| Language quality | Arabic and English clarity and terminology |
| Missing information | Appropriate handling of incomplete evidence |
| Editing | Preservation of unaffected content and manual changes |
| Performance | Response time, memory consumption, and inference cost |

Economic interpretations will require review by someone with relevant domain knowledge. User testing will compare completion time and output quality against a manual workflow.

Document content will be treated as evidence rather than executable instructions. Model tool requests will be limited to approved functions with validated inputs.

## 10. Deployment and Maintenance

The initial prototype will run locally with persistent document storage and a saved search index. Cloud deployment can follow once resource requirements have been measured.

### Proposed Technology Stack

| Layer | Proposed Technology |
| --- | --- |
| Application logic | Python |
| Data processing | Pandas and NumPy |
| PDF extraction | pdfplumber, with separate OCR where required |
| Embeddings | BGE-M3 |
| Vector search | FAISS |
| Keyword retrieval | BM25 |
| Reranking | BGE reranker v2 M3 |
| Generation | Qwen3-8B |
| Model runtime | Ollama |
| Database | SQLite |
| Interface and charts | Streamlit and Plotly |
| Testing and version control | pytest and Git |

### Compute and Hosting

Hardware requirements will be determined through inference benchmarks. Quantization will be evaluated as a way to reduce model memory requirements. Model access will be controlled if the application is hosted remotely.

### Data Updates

The update process will:

1. Retrieve newly published or revised material.
2. Detect changed files.
3. Preserve previous source versions.
4. Process new or changed content.
5. Refresh affected index entries and numerical records.

Existing reports will retain their original evidence snapshots rather than silently changing when sources are updated.

## 11. Optional Product Extensions

| Extension | Additional User Benefit |
| --- | --- |
| Meeting preparation | Produce discussion points, anticipated questions, and evidence-linked answers |
| Delivery templates | Generate Word, presentation, and spreadsheet outputs using established templates |
| Decision follow-up | Record decisions, responsible owners, deadlines, and subsequent outcomes |

Selection will depend on user feedback and implementation capacity. These extensions will follow completion of the core analytical workflow. No unique selling proposition has yet been validated.

## 12. Implementation Sequence and Deliverables

| Stage | Main Deliverable |
| --- | --- |
| 1. Data verification | A documented wheat-price series and relevant report collection |
| 2. Ingestion | Extracted content, normalized data, and source metadata |
| 3. Numerical functions | Tested comparisons and scenario calculations |
| 4. Retrieval | Evaluated bilingual search and evidence selection |
| 5. Report generation | Evidence-supported narratives with references |
| 6. Interface development | Charts, scenario controls, and section editing |
| 7. End-to-end evaluation | Quality and performance results for the complete workflow |
| 8. Optional extension | One additional feature selected through user feedback |

The pilot deliverable will demonstrate one complete analyst task: selecting periods, comparing wheat prices, retrieving explanatory evidence, adjusting a scenario, and producing a sourced report that can be reviewed and edited.
