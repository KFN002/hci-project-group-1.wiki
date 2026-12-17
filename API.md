# API overview

The **Document Reviewer API** (v1.0.0) is a backend whose roles include extracting text from uploaded documents, using a local model, selected by the user, to generate structured reviews and handle follow-up questions. It also includes middleware to enforce upload size limits and cap concurrent review requests.

## Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the main HTML web application interface (`index.html`) |
| `GET` | `/health` | Basic liveness check returning `{"status": "ok"}` |
| `GET` | `/ready` | Readiness check verifying that Ollama is reachable and the configured model is installed |
| `GET` | `/api/config` | Returns the active default model, supported file extensions, and upload/processing limits |
| `GET` | `/api/models` | Lists the default model, supported models, and models currently installed in Ollama |
| `POST` | `/api/reviews` | Accepts uploaded files and optional context to extract text and generate a review summary |
| `POST` | `/api/reviews/followup` | Answers follow-up prompts based on an existing review summary and previously extracted source data |