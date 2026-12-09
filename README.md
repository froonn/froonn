# Hi, I'm Kiryl Matalianets (`froonn`)

Final-year Artificial Intelligence student at BSUIR focused on **Python backend engineering**, **LLM integrations**, and **DevOps / application security**.

I build self-hosted backend services with FastAPI, PostgreSQL, and Docker — combining deterministic engineering with LLM pipelines (RAG, MCP, structured extraction) and automated CI verification. Open to **part-time (~20 h/week)** remote or hybrid roles in **Python Backend / LLM** or **Junior DevOps**.

## Featured Projects

| Project | Overview | Stack |
| --- | --- | --- |
| [**EDM-Auditor**](https://github.com/froonn/EDM-Auditor) | Hybrid LLM + deterministic legal compliance auditor for `TXT`/`DOCX`/`PDF` documents: `pgvector` HNSW RAG, async `SKIP LOCKED` job workers, SSE progress streaming, RBAC, and standalone HTML reports. | Python, FastAPI, PostgreSQL (`pgvector`), Alembic, Gemini, React, TypeScript, Docker Compose, GitHub Actions |
| [**Belarusian Demography**](https://github.com/slavikovics/Demography) *(team)* | Demographic analytics & cohort-component forecasting platform on 2010–2025 Belstat SDMX-JSON data with holdout backtesting (`MAE/MAPE/RMSE`) and a custom MCP server for an LLM data-chat agent. | Python, FastAPI, MCP, OpenRouter LLM, React, Vite, Vitest, Docker Compose, GitHub Actions |
| [**BookVox**](https://github.com/froonn/BookVox) | Self-hosted multi-voice audiobook studio (`EPUB`/`FB2`/`TXT` → `M4B`/`MP3`/`WAV`) with deterministic `span-ID` LLM dialogue annotation, dual local CUDA / Google Colab `ChatterboxTTS` orchestration, and FFmpeg loudness mastering. | Python, FastAPI, React, TypeScript, ChatterboxTTS, FFmpeg, `pytest`, Docker, GitHub Actions |
| [**SecureVaultLab**](https://github.com/froonn/SecureVaultLab) | Hardened FastAPI web app behind Nginx (`TLS 1.2/1.3`, HSTS, strict CSP, rate limiting) featuring Argon2id, SHA-256 server-side sessions, HMAC CSRF, RBAC, Fernet field encryption, 18 security tests, and an audit report. | Python, FastAPI, SQLAlchemy, SQLite, Argon2id, Fernet, Nginx, Docker Compose, `pytest`, GitHub Actions |

## Tech Stack

- **Backend & Data:** Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL (`pgvector`), SQLite, REST APIs, SSE, `pytest`
- **AI & LLM Engineering:** OpenAI-compatible & Gemini APIs, RAG, Model Context Protocol (MCP), deterministic LLM workflows
- **DevOps & Security:** Docker, Docker Compose, GitHub Actions CI, Nginx, Linux, Git, TLS / CSP / RBAC / OWASP security controls
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
