# LLM Client (Week 2)

A provider-agnostic LLM client built in Python, cleanly decoupling the client interface from underlying backends (e.g., Google Gemini and local Ollama).

## Features

- **Provider-Agnostic Interface**: Abstract base class (`LLMProvider`) allows swapping between different LLM backends without changing application code.
- **Google Gemini Provider**: Uses `google-genai` SDK with `gemini-3.1-flash-lite`.
- **Local Ollama Provider**: Connects to local Ollama instance (`llama3.2`).
- **Simulated Provider**: Enables offline testing without API keys.
- **Unit Tests**: Built-in test suite using `unittest` and `pytest`.

## Project Structure

```text
├── llm_client.py     # Core abstract provider interface and implementations
├── main.py           # Interactive CLI prompt (Gemini / Ollama)
├── demo.py           # Offline demo using simulated provider
├── test_client.py    # Unit tests
├── requirements.txt  # Python package dependencies
├── .env.example      # Template for environment variables
└── README.md
```

## Setup & Installation

1. **Activate Virtual Environment**:
   ```powershell
   & ".\week2-LLM Client\.venv\Scripts\Activate.ps1"
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**:
   Copy `.env.example` to `.env` and add your Gemini API key:
   ```env
   GEMINI_API_KEY="your_api_key_here"
   ```

## Running the Application

### 1. Interactive CLI
```bash
python main.py
```

### 2. Offline Demo
```bash
python demo.py
```

### 3. Run Unit Tests
```bash
pytest test_client.py
```
