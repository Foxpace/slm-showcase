<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Lab result extraction with a local model icon">
</p>

<h1 align="center">Lab result extraction with a local model</h1>

<p align="center">
  Explore extraction, validation, and search in one Python notebook.
</p>

<p align="center">
  <img alt="Python 3.13+" src="https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&amp;logoColor=white">
  <img alt="Runtime llama.cpp" src="https://img.shields.io/badge/Runtime-llama.cpp-385880">
  <img alt="Search ChromaDB" src="https://img.shields.io/badge/Search-ChromaDB-993C26">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

A lab result can appear in a sentence, a structured record, or the answer to a search. The [notebook](main.ipynb) walks through each representation with example data so you can inspect what the model extracted before querying the collection.

Use sample data for this experiment. Model output can contain errors.

## Project overview

The notebook (`main.ipynb`) implements:

- **Lab result conversion** with structured Pydantic-AI output
- **Information extraction** from unstructured medical text with LangExtract
- **Semantic search** over patient lab results with ChromaDB
- **A FastAPI endpoint** (`POST /patient_extractions/`) for the combined analysis pipeline

Both Pydantic-AI and LangExtract connect to llama.cpp through its OpenAI-compatible API.

## Prerequisites

- Python 3.13+
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- [Homebrew](https://brew.sh/)

## Installation

Install llama.cpp from Homebrew, then install the Python dependencies:

```bash
brew install llama.cpp
uv sync
```

## Start the llama.cpp server

Run the Homebrew-installed server. llama.cpp downloads and caches the requested GGUF model from Hugging Face automatically:

```bash
llama-server \
  -hf Qwen/Qwen3-0.6B-GGUF:Q8_0 \
  --alias qwen3-0.6b \
  --jinja \
  --host 127.0.0.1 \
  --port 8000
```

The notebook connects to `http://localhost:8000/v1`. If you use another model, keep `--alias` and the notebook's `MODEL_NAME` identical. The `--jinja` flag enables the model's chat template and tool calling for Pydantic-AI's structured output.

Then open `main.ipynb` and run its cells in order.

## Verify the server

```bash
curl http://localhost:8000/v1/models
```

A successful response should list `qwen3-0.6b`.

## Troubleshooting

### Connection error

If a notebook cell cannot connect to `localhost:8000`, start the llama.cpp server and confirm the `/v1/models` request succeeds.

### Model not found

If the server rejects `qwen3-0.6b`, make sure its `--alias` matches `MODEL_NAME` in the notebook.

### Installation or acceleration issues

Run `brew update` and reinstall the `llama.cpp` formula. Homebrew provides prebuilt bottles on supported macOS and Linux platforms.

### Pydantic validation error

Smaller models may not reliably produce schema-conformant output. Try rerunning the request or use a larger instruct model with a compatible chat format.

### ChromaDB collection error

Run the notebook cells in order so the in-memory collection exists before querying it.

## Project structure

```text
slm-showcase/
├── main.ipynb
├── patient.json
├── README.md
└── pyproject.toml
```
