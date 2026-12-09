# AI Document Assistant

Upload PDFs, ask questions about their contents, and see the source filename and page number for each cited passage. The Flask app uses local embeddings to search your documents and Google Gemini to generate answers from the retrieved text.

## Run locally

You’ll need Python, Git, and a [Gemini API key](https://ai.google.dev/gemini-api/docs/api-key).

Clone the repository and open the project folder.

```sh
git clone https://github.com/w41k3r0/AI-Document-Assistant.git
cd AI-Document-Assistant
```

### 1. Create a virtual environment and install dependencies

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS or Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 2. Configure the app

Create a file named `.env` next to `app.py` and fill in these values.

```dotenv
GOOGLE_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-3.8-flash
SESSION_KEY=your-generated-session-key
```

Use a [Gemini model ID](https://ai.google.dev/gemini-api/docs/models) available to your API key. To generate a session key, run the command below with `python` on Windows or `python3` on macOS or Linux, then paste the output into `SESSION_KEY`. Keep `.env` out of version control.

```sh
python -c "import secrets; print(secrets.token_hex(32))"
```

### 3. Start Flask

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\python.exe app.py
```

**macOS or Linux**

```bash
.venv/bin/python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000), upload a text-based PDF, and ask a question it can answer. Check the cited page against the original PDF.

## How it works

1. PyMuPDF extracts text page by page. LangChain splits the text into chunks with filename and page metadata.
2. Sentence Transformers embeds the chunks locally using `all-MiniLM-L6-v2`, and FAISS indexes the vectors for similarity search.
3. When you ask a question, the app sends the question and the retrieved passages, including their filename and page metadata, to Gemini. The interface shows the answer and its cited sources.

The interface uses Tailwind CSS and JavaScript to upload files and submit questions without reloading the page.

## Limits and deployment notes

- Each upload request accepts up to five PDFs, with a 20 MiB limit for the entire request. Each question can contain up to 2,000 characters.
- Use PDFs with selectable text. Image-only scans require OCR before upload.
- The app removes temporary PDF files after processing. The search index lives in the Flask process’s memory. A new upload replaces the current collection, and a restart requires you to upload the PDFs again.
- The app has no user accounts, persistent conversation history, or built-in rate limiting.
- A free Render service can [spin down when idle](https://render.com/docs/free#spinning-down-on-idle). This project’s startup time and memory usage on Render haven’t been benchmarked.
