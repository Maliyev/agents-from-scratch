# Basic LLM API

This project is the first stage of the `agents-from-scratch` learning repository.

## Goal

Understand how a Python program communicates with a large language model API.

The project will cover:

* HTTP requests and responses
* JSON serialization and deserialization
* API keys and environment variables
* The official Gemini SDK
* Conversation history
* Token usage
* Streaming responses
* Error handling

## Current status

The initial Python project structure and virtual environment have been created.

No LLM API calls are implemented yet.

## Run the project

Activate the virtual environment:

```powershell
.venv\Scripts\Activate.ps1
```

Run the program:

```powershell
python main.py
```

Expected output:

```text
Basic LLM API project is ready.
```

## Environment variables

Copy `.env.example` to `.env` when API access is added.

Never commit the real `.env` file or an API key.
