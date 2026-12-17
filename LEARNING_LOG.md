# Learning Log

## Session 1–2 — 2026-12-17 — Environment setup

### What I built
- Fresh Windows dev environment: VS Code, Python 3.12, Git (installed via winget).
- Public repo `ai-data-analyst-uc` with README, MIT license and Python .gitignore.
- Isolated Python environment (`.venv`) inside the project.
- Secrets setup: `.env` (local only, ignored by Git) and `.env.example` (committed as documentation).
- Claude API account with prepaid credits and a dedicated API key.

### Concepts learned
- **venv:** each project gets its own isolated Python, so dependencies don't leak between projects ("works on my machine" prevention).
- **PowerShell execution policy:** Windows blocks scripts by default. `RemoteSigned` at `CurrentUser` scope allows local scripts only. Alternative without changing policy: call `.venv\Scripts\python.exe` directly.
- **Git flow:** `add` (choose what goes in) → `commit` (snapshot in local history) → `push` (publish to GitHub). Always run `git status` before committing.
- **.gitignore vs .env.example:** the code knows the *name* of a secret, never its *value*.
- **Billing:** chat subscription credits and API credits are separate products and budgets.
- **Token economics:** cost = input tokens + output tokens. With Haiku, output costs 5x input, so concise answers are also a cost optimization. Estimated ~$0.0005 per RAG question.

### Mistakes and how I fixed them
- **Typos in commands** (`python - version`, `.\venv` instead of `.\.venv`, `cod`). Lesson: the terminal is literal; use Tab