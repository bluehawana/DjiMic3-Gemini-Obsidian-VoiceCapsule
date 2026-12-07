# Personal Voice Capsule

Turn voice recordings (for example from a DJI Mic 3) into Obsidian notes. Audio is transcribed with Google Gemini and saved as formatted Markdown in your vault, either from the command line or through a small web app with an upload page and dashboard.

The idea is to capture thoughts by speaking, for example explaining a topic aloud in the style of the Feynman technique, and have them land as searchable notes without manual typing. It runs on your own API key instead of a subscription transcription service.

## Features

- **Gemini transcription** (`scripts/python/transcribe.py`): transcribes an audio file or a folder, with language auto-detection or a fixed language; `--test` checks the API connection
- **Obsidian sync** (`scripts/python/obsidian_sync.py`): writes a transcription as a Markdown note with front matter and a category into the inbox folder of your vault
- **Web app** (`web-app/`): FastAPI service with an upload page, background processing jobs with progress, and a dashboard
- **Deployment**: Dockerfile, docker-compose and Nginx configs for a Linux server

## Tech stack

Python 3, Google Generative AI SDK (Gemini), FastAPI, Uvicorn, python-dotenv, rich, boto3 (Cloudflare R2), vanilla JavaScript front end, Docker, Nginx.

## How it works

```
DJI Mic 3 recording
      |
      v
Upload (web app) or file path (CLI)
      |
      v
Gemini transcription  -->  Obsidian note (Markdown + front matter) in the vault inbox
```

## Getting started

### Command line

```bash
git clone https://github.com/bluehawana/DjiMic3-Gemini-Obsidian-VoiceCapsule.git
cd DjiMic3-Gemini-Obsidian-VoiceCapsule

pip install -r scripts/python/requirements.txt
cp .env.example .env            # set GEMINI_API_KEY and OBSIDIAN_VAULT_PATH

python scripts/python/transcribe.py --test
python scripts/python/transcribe.py recording.wav --output recording.txt
python scripts/python/obsidian_sync.py recording.txt --title "My idea"
```

`scripts/python/requirements.txt` includes optional extras (Whisper, Anthropic, NotebookLM clients); the minimum is `google-generativeai python-dotenv PyYAML pydub rich`.

### Web app

```bash
cd web-app
pip install -r requirements.txt
cp .env.example .env
python main.py                  # http://localhost:8000, dashboard at /dashboard
# or
docker compose up -d
```

API: `POST /api/upload`, `GET /api/status/{job_id}`, `GET /api/result/{job_id}`, `DELETE /api/job/{job_id}`, `GET /api/health`.

### Configuration

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio API key (required) |
| `GEMINI_MODEL` | Gemini model, e.g. `gemini-1.5-flash` |
| `OBSIDIAN_VAULT_PATH`, `OBSIDIAN_INBOX_FOLDER` | Where notes are written |
| `TRANSCRIPTION_LANGUAGE` | `auto` or a language code |
| `UPLOAD_DIR`, `MAX_FILE_SIZE`, `CLEANUP_AFTER_HOURS` | Web app upload handling |
| `CF_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME` | Cloudflare R2 storage (optional) |

## Documentation

- [docs/QUICKSTART.md](docs/QUICKSTART.md), [docs/WORKFLOW.md](docs/WORKFLOW.md), [docs/TECH-STACK.md](docs/TECH-STACK.md), [docs/PHILOSOPHY.md](docs/PHILOSOPHY.md)
- [ARCHITECTURE.md](ARCHITECTURE.md), [DEPLOYMENT.md](DEPLOYMENT.md), [DASHBOARD.md](DASHBOARD.md), [R2_SETUP.md](R2_SETUP.md), [SETUP-CHECKLIST.md](SETUP-CHECKLIST.md)

## Project status

Work in progress.

- The transcription and Obsidian note pipeline works from the CLI and through the web app upload flow.
- Web app jobs are kept in memory and are lost on restart.
- The notes list, R2 backup/import and bulk Obsidian export endpoints are placeholders; `web-app/r2_storage.py` has the storage client but it is not wired in yet.
- Planned: automatic processing when the microphone is connected, AI tagging and linking of notes, local Whisper transcription, NotebookLM sync.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
