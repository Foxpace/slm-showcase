# Medical Lab Results Extraction and Analysis

This project demonstrates medical lab result extraction and analysis using LLMs, Pydantic for data validation, and ChromaDB for semantic search.

## Project Overview

The notebook (`main.ipynb`) implements:

- **Lab Result Conversion**: Using pydantic-ai agents to convert between different lab measurement units
- **Information Extraction**: Using langextract to extract structured medical data from unstructured text
- **Semantic Search**: Using ChromaDB to store and search patient lab results

## Prerequisites

### System Requirements

- Python 3.10+
- macOS (or Linux/Windows with appropriate shell)

### Required Services

- **Ollama**: Running locally on `http://localhost:11434` with at least one model installed

## Installation

### Platform-Specific Setup

#### macOS/Linux

### 1. Install Ollama

Download and install Ollama from [ollama.ai](https://ollama.ai)

### 2. Pull Required Models

```bash
ollama pull qwen3:1.7b
# Optional alternatives:
# ollama pull qwen3:0.6b
# ollama pull qwen3:8b
# ollama pull llama3.2:1b
# ollama pull llama3.2:3b
```

### 3. Start Ollama Server

```bash
ollama serve
```

This will start the Ollama API on `http://localhost:11434`

### 4. Install Python Dependencies

Install the required Python packages using `uv`:

```bash
uv sync
```

If you don't have `uv` installed, please visit [UV official website](https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_1)

#### Windows

### 1. Install Ollama

Download the Ollama installer from [ollama.ai](https://ollama.ai) and run the `.exe` file. The installer will guide you through the setup process. Once installed, simply open the Ollama application from your Start Menu - it will automatically start the API server on `http://localhost:11434`.

### 2. Pull Required Models

Open PowerShell or Command Prompt and run:

```powershell
ollama pull qwen3:1.7b
```

### 3. Install Python Dependencies

First, install `uv` on Windows. See the [official uv installation guide](https://docs.astral.sh/uv/getting-started/installation/) for detailed instructions.

And use then:

```bash
uv sync
```

## Troubleshooting

### Ollama Connection Error

``` bash
Error: Failed to connect to http://localhost:11434
```

**Solution:** Ensure Ollama is running with `ollama serve`

### Model Not Found

``` bash
Error: Model 'qwen3:1.7b' not found
```

**Solution:** Pull the model with `ollama pull qwen3:1.7b`

### Pydantic Validation Error

``` bash
ValidationError: validation error for PatientsData
```

**Solution:** Ensure `patients.json` matches the expected structure with required fields (date, patient, content)

### ChromaDB Collection Error

``` bash
Error: Collection 'medical_lab_results' not found
```

**Solution:** Run Cell 7 to initialize the collection before running Cell 9

## Project Structure

``` bash
fit-stu/
├── main.ipynb              # Main notebook with all workflows
├── patients.json           # Sample patient lab data
├── README.md              # This file
└── pyproject.toml         # Python project configuration
```
