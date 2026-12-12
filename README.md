# CustomGPT

Password-gated Streamlit chat UI for OpenAI (GPT-4o), with persistent JSON chat history and file / image upload analysis.

> **Note:** Inputs (including uploaded documents) are sent to the third-party model API named above. API keys belong in Streamlit secrets or environment variables and must never be committed.

**Status:** Prototype. Single-file app (`customgpt.py`) with dependencies pinned to early-2024 versions; see [Status and limitations](#status-and-limitations).

## What it does

- Asks for an app password, compared against `app_password` in Streamlit secrets, before the chat interface is shown.
- Uses the OpenAI API key from secrets (`openai_api_key`) or one entered in the UI; either is checked with `models.list` before use.
- Chats with `gpt-4o` (temperature 0.1), sending the stored conversation as context, and saves every message to `chat_history.json` (loaded on startup).
- **Analyze Files** in the sidebar accepts txt, pdf, csv, json, py, md, png, jpg and jpeg. Non-image files over 5 MB are rejected; the limit is not applied to images. Text files are read directly, PDFs with PyPDF2 and CSVs with pandas; the extracted text is added to the conversation as a user message, so the model sees it with your next chat message.
- Images are converted to RGB, downscaled to fit 1024 x 1024, re-encoded as JPEG and sent to GPT-4o vision, whose reply (up to 500 tokens) is added to the chat as an assistant message.

## Quick start

Use Python 3.12 or earlier: the pinned pandas 2.1.4 and Pillow 10.2.0 predate Python 3.13.

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install "httpx<0.28"
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install "httpx<0.28"
```

Create `.streamlit/secrets.toml` (keep it out of version control):

```toml
app_password = "your-app-password"
openai_api_key = "your-openai-api-key"
```

`openai_api_key` is optional if you choose **Enter API Key Manually** in the app.

Run:

```bash
streamlit run customgpt.py
```

Log in with the app password, pick how to supply the OpenAI key, then chat or use **Analyze Files** in the sidebar.

## How it works

- `customgpt.py` keeps login state, the API key and the message list in `st.session_state`. The OpenAI step is skipped once a key has been validated in the session; **Logout** clears both the login and the key.
- Each chat turn sends a fixed system prompt plus every stored message to `client.chat.completions.create(model="gpt-4o")`. The **Show Full History** checkbox and **Clear Display** button only change what is displayed (all messages vs the last 10), not what is sent.
- Image analysis is a separate single-message request (`chat_with_openai_vision`) that does not include the earlier conversation.
- **Clear History** (when there are messages) renames `chat_history.json` to `chat_history_backup_<timestamp>.json` and starts a new empty history file.
- In-app page title: "OpenAI Chat Interface".

## Status and limitations

- **Shared history file.** History is one server-side `chat_history.json` in the working directory. Every session reads and writes the same file, so everyone who logs in sees and adds to the same conversation, and backups from **Clear History** stay on the server. Do not deploy it for more than one user as-is. On hosts with ephemeral storage (such as Streamlit Community Cloud) the file is lost when the app restarts.
- **Requires an older Streamlit.** The code calls `st.experimental_rerun()`, which Streamlit deprecated in favor of `st.rerun()` and has since removed. Keep the pinned `streamlit==1.31.0`; upgrading Streamlit needs that code change first.
- **Needs httpx older than 0.28.** The pinned `openai==1.12.0` allows any `httpx<1`, so a fresh install gets httpx 0.28 or later, which removed the `proxies` argument that openai 1.12.0 passes. `openai.OpenAI(...)` then raises a `TypeError`, and because `validate_api_key` uses a bare `except`, every API key (from secrets or typed in) is reported as invalid. The Quick start pins `httpx<0.28` to avoid this.
- **Unbounded context.** The full history is sent on every turn, so long conversations or large uploaded files grow token cost and can exceed the model's context window.
- **Duplicate prompt.** The new user message is appended to the history before the request is built and then appended again, so the model receives the latest prompt twice.
- **Dependencies.** `requirements.txt` pins `python-dotenv` (never imported) and `requests` (imported but unused). PyPDF2 is no longer maintained upstream; its successor is `pypdf`.
- The app password is compared with `==` rather than a constant-time comparison.
- No automated tests.

## License

Released under the [MIT License](LICENSE).
