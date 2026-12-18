# Evidence-Based AI Verification Layer
### Detecting potentially unsupported AI-generated answers through evidence-based verification

An individual AI/software research project exploring how AI-generated answers can be checked against available evidence. The repository contains an offline V2 verification pipeline and a separate online evidence-verification extension.

> **Important:** A verification result is an evidence assessment, not a guarantee that an answer is true. Users should inspect the cited sources, dates, and context before relying on a result.

## Project overview

Large Language Models can produce answers that sound convincing while containing incorrect or unsupported claims. This project investigates a lightweight verification approach that compares answer text with reference context, then explores an online extension that retrieves web evidence and evaluates individual claims.

## Repository contents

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

## System versions

### 1. Offline V2

The offline notebook contains the baseline verification workflow, dataset evaluation, error analysis, threshold-based classification, and manual testing utilities.

Notebook: [`Pipeline_V2_HaluEval.ipynb`](notebooks/Pipeline_V2_HaluEval.ipynb)

### 2. Online Evidence Verification

The online notebook adds a separate evidence-retrieval and claim-assessment layer. Its documented components include:

- Gemini and Groq as configurable AI providers, with provider fallback.
- Tavily as a separate web-search API.
- Claim decomposition and claim-level evidence assessment.
- Source management, including curated and user-added domains.
- Source relevance, independence, and reliability checks.
- A Gradio interface for entering questions and reviewing results.

The online extension is kept in a separate notebook so that the original offline V2 implementation remains available independently.

Notebook: [`V2_Online_Evidence_Verification.ipynb`](notebooks/V2_Online_Evidence_Verification.ipynb)

## Experimental comparison

The supplied comparison graphic reports the following accuracy values for the compared approaches:

| Approach | Reported accuracy |
|---|---:|
| V1 – Lexical Similarity | 84.5% |
| Normalized Lexical (V2) | 92.0% |
| NLI Balance | 78.0% |
| TF-IDF | 49.0% |
| EWCV | 21.0% |

These values are reproduced from the project's comparison graphic. Refer to the corresponding notebook and its evaluation setup when interpreting or reproducing the results. Results from different datasets, splits, thresholds, or diagnostic runs should not be treated as directly interchangeable.

![Experimental comparison](results/experimental_comparison.png)

## Project poster

![Evidence-Based AI Verification poster](docs/project_poster.png)

## Online interface screenshots

### Question input
![Question input interface](docs/screenshots/question_input_interface.png)

### API provider configuration
![API provider settings](docs/screenshots/api_provider_settings.png)

### Source management
![Source manager](docs/screenshots/source_manager_add_source.png)

### Verification result
![Verification result example](docs/screenshots/verification_result_example.png)

## Setup

Python 3.10+ is recommended.

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd AI-Hallucination-Detection
pip install -r requirements.txt
```

Open either notebook in Google Colab or Jupyter Notebook and run its cells in order. The online notebook may require API credentials for the selected services.

## API keys and security

- Do not commit API keys, tokens, passwords, or private credentials.
- Enter credentials only through the notebook's intended runtime input/configuration interface.
- Never place real credentials in screenshots, notebook outputs, or source files.
- Review the repository history before making it public. Removing a key from the latest file does not remove it from previous Git commits; revoke and replace any key that was exposed.

## Limitations

- The offline lexical approach depends on the quality and coverage of the reference context.
- Lexical overlap is not the same as semantic entailment and can miss paraphrases or subtle contradictions.
- Online verification depends on search coverage, source availability, source quality, and the correctness of claim decomposition.
- A domain appearing in a curated-source list is not, by itself, proof that every page on that domain is reliable.
- The system should be treated as a decision-support tool, not an authoritative fact-checking guarantee.

## Technologies

Python, Jupyter Notebook, Google Colab, Pandas, NumPy, scikit-learn, Matplotlib, Gradio, Gemini API, Groq API, Tavily Search API, and HaluEval.

## Author

**Yehia Mohamed Yehia**  
AI & Data Science Student | Software Developer

Developed as an individual science and engineering research project for ISEF.

---

*Building trust in AI through evidence, not assumptions.*
