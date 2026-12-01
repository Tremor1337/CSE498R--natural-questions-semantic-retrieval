# Natural Questions Semantic Retrieval

A Jupyter research project for building and evaluating a semantic retrieval pipeline over Google’s Natural Questions dataset. The project streams the compressed dataset, extracts usable question-answer records, creates a 20,000-example subset, chunks Wikipedia contexts, embeds them with SentenceTransformers, and searches them with FAISS.

The final notebook adds query rewriting, optional keyword filtering, and sentence-level extractive answer selection to form a lightweight retrieval-augmented question-answering workflow.

## Features

- Streaming inspection of the compressed Natural Questions JSONL dataset
- Short-answer extraction from annotated token spans
- HTML-like Wikipedia tag removal and whitespace normalization
- Reproducible 20,000-record working subset
- Context chunking with 420-word windows and 140-word overlap
- `all-MiniLM-L6-v2` sentence embeddings
- Cosine-similarity search using normalized vectors and FAISS `IndexFlatIP`
- Top-5 semantic retrieval
- Query rewriting for retrieval-focused phrasing
- Optional keyword filtering with semantic-search fallback
- Sentence-level answer extraction from the strongest retrieved chunk
- Included small-scale retrieval and RAG evaluation results

## Repository Contents

| Path | Purpose |
| --- | --- |
| `dataset inspection.ipynb` | Inspects the Natural Questions schema and validates question, context, and short-answer extraction |
| `semantic retrieval system.ipynb` | Builds the subset, embeddings, FAISS indexes, retrieval pipeline, and extractive answer selector |
| `data/*.csv` | Small evaluation outputs comparing retrieval and generation configurations |
| `data/retrieval_eval_top5_smart.json` | Top-5 retrieval evaluation results |
| `requirements.txt` | Python dependencies for reproducing the notebooks |

Large downloaded and generated artifacts are intentionally excluded from Git.

## Pipeline

```text
Natural Questions JSONL
        │
        ▼
Stream and extract annotated records
        │
        ▼
Clean Wikipedia context and create 20k subset
        │
        ▼
Chunk contexts with overlap
        │
        ▼
SentenceTransformer embeddings
        │
        ▼
FAISS cosine-similarity index
        │
        ▼
Query rewrite + optional keyword filter
        │
        ▼
Top-k contexts + sentence-level answer extraction
```

## Requirements

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab
- Enough local storage for the Natural Questions dataset and generated indexes
- Several gigabytes of RAM for the 20,000-record embedding and FAISS workflow

## Setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/Tremor1337/CSE498R--natural-questions-semantic-retrieval.git
cd CSE498R--natural-questions-semantic-retrieval

python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS or Linux
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

Download the simplified Natural Questions training set from the [Google Natural Questions project](https://github.com/google-research-datasets/natural-questions) and place it in the repository root with this filename:

```text
v1.0-simplified_simplified-nq-train.jsonl.gz
```

The dataset is not included because it is approximately 4.5 GB. Review the dataset’s source terms and documentation before use.

## Usage

Start Jupyter:

```bash
jupyter notebook
```

Run the notebooks in this order:

1. `dataset inspection.ipynb`
2. `semantic retrieval system.ipynb`

The notebooks use the current working directory as the project root and create generated artifacts inside `data/`. Large subsets, embeddings, and FAISS indexes remain ignored by Git.

## Included Evaluation Artifacts

The repository retains the compact CSV and JSON evaluation outputs so retrieval and RAG experiments can be reviewed without publishing the multi-gigabyte dataset or indexes. These include comparisons of top-1 and top-3 generation, grounded baselines, selective pipelines, manual evaluation, and LLM-judged results.

## Authors

- Redwan Ibney Hasan
- Tabassum Islam
- Zahin Maisha Islam

## License

No license has been specified. All rights are reserved by the authors.
