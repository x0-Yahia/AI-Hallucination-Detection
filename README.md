# Evidence-Based AI Verification Layer
### A Two-Part Approach to Detecting AI Hallucinations Through Evidence-Based Verification

An AI research and software project designed to evaluate AI-generated answers by comparing their claims with supporting evidence. The project combines an offline verification pipeline with an online evidence-retrieval extension.

## Overview

Large Language Models (LLMs) can generate fluent and confident responses that may contain inaccurate or unsupported information, commonly known as **AI hallucinations**.

The Evidence-Based AI Verification Layer explores a practical approach to identifying potentially unsupported answers. It evaluates the relationship between generated answers and available evidence, and provides an online workflow for retrieving sources and assessing individual claims.

## Project Components

### 1. Offline Verification – V2

The offline pipeline implements the project's V2 verification approach and supports dataset-based evaluation, threshold-based classification, and error analysis.

**Notebook:** [`Pipeline_V2_HaluEval.ipynb`](notebooks/Pipeline_V2_HaluEval.ipynb)

### 2. Online Evidence Verification

The online extension adds a source-retrieval and claim-assessment workflow through an interactive Gradio interface.

**Main components:**
- **Gemini API:** AI answer generation and evidence reasoning.
- **Groq API:** Alternative AI provider and fallback option.
- **Tavily Search API:** Web search and evidence retrieval.
- **Claim decomposition:** Breaks an answer into individual claims for assessment.
- **Source management:** Supports curated sources and user-added domains.
- **Provider selection:** Allows users to configure the preferred AI provider and fallback.
- **Interactive interface:** Enables users to submit questions and review verification results.

**Notebook:** [`V2_Online_Evidence_Verification.ipynb`](notebooks/V2_Online_Evidence_Verification.ipynb)

The online extension is maintained separately from the offline V2 notebook.

## Experimental Evaluation

The project explored multiple approaches for detecting potentially hallucinated answers. The comparison below reproduces the accuracy values shown in the project's experimental comparison graphic.

| Approach | Accuracy |
|---|---:|
| V1 – Lexical Similarity | 84.5% |
| Normalized Lexical (V2) | **92.0%** |
| NLI Balance | 78.0% |
| TF-IDF | 49.0% |
| EWCV | 21.0% |

The Normalized Lexical V2 approach achieved the highest reported accuracy among the compared methods in this experiment.

![Experimental comparison of verification approaches](results/experimental_comparison.png)

## Project Poster

![Evidence-Based AI Verification Layer project poster](docs/project_poster.png)

## Online Interface

### Question Verification
Users can enter a question and start the analysis process through the Gradio interface.

![Question input interface](docs/screenshots/question_input_interface.png)

### AI Provider Configuration
The interface allows users to select the primary AI provider and the fallback provider.

![AI provider settings](docs/screenshots/api_provider_settings.png)

### Source Management
Users can manage sources and configure domains used during evidence retrieval.

![Source management interface](docs/screenshots/source_manager_add_source.png)

### Verification Output
The interface presents the generated answer and the overall evidence assessment.

![Verification result example](docs/screenshots/verification_result_example.png)

### Provider and Evidence Status
The interface also displays provider attempts and evidence assessment information.

![Provider attempts and evidence status](docs/screenshots/provider_attempts_and_evidence_status.png)

## Repository Structure

```text
AI-Hallucination-Detection/
├── notebooks/
│   ├── Pipeline_V2_HaluEval.ipynb
│   └── V2_Online_Evidence_Verification.ipynb
├── docs/
│   ├── project_poster.png
│   └── screenshots/
│       ├── api_provider_settings.png
│       ├── curated_sources_table.png
│       ├── question_input_interface.png
│       ├── source_manager_add_source.png
│       ├── verification_result_example.png
│       ├── provider_attempts_and_evidence_status.png
│       └── offline_evaluation_output.png
├── results/
│   └── experimental_comparison.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### Requirements

Python 3.10 or later is recommended.

### Installation

```bash
git clone <YOUR-REPOSITORY-URL>
cd AI-Hallucination-Detection
pip install -r requirements.txt
```

### Running the Notebooks

Open the desired notebook in Google Colab or Jupyter Notebook and run its cells in order.

- For the offline verification pipeline, open `notebooks/Pipeline_V2_HaluEval.ipynb`.
- For online evidence verification, open `notebooks/V2_Online_Evidence_Verification.ipynb`.

The online workflow uses API credentials for the selected AI provider and Tavily Search API. Configure your own credentials in the notebook's intended input fields before running the online workflow.

## Evaluation Metrics

The project uses quantitative evaluation to study classification performance. Relevant metrics include:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
- PR-AUC

## Technologies

**Programming and analysis:** Python, Pandas, NumPy, scikit-learn, Matplotlib

**AI and evidence retrieval:** Gemini API, Groq API, Tavily Search API

**Interface and experimentation:** Gradio, Jupyter Notebook, Google Colab

**Dataset:** HaluEval

## Research Scope

The project focuses on evidence-based assessment of AI-generated answers. Its performance depends on the available context, evidence coverage, source quality, and the verification method used. The system is intended to support the review of AI-generated information by making evidence and assessment results easier to inspect.

## Author

**Yehia Mohamed Yehia**  
AI & Data Science Student | Software Developer

An individual science and engineering research project developed for ISEF.

---

*Building more reliable AI systems through evidence-based verification.*
