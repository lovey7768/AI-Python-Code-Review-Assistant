# AI-Python-Code-Review-Assistant
An intelligent, dual-engine code analysis assistant — combining deterministic static analysis with context-aware generative AI to produce accurate, actionable Python code reviews.

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B.svg)](https://streamlit.io/)
[![AI Engine](https://img.shields.io/badge/Gemini_2.5_Flash-Google_GenAI_SDK-orange.svg)](https://aistudio.google.com/)
[![Static Linter](https://img.shields.io/badge/Linter-flake8-yellowgreen.svg)](https://flake8.pycqa.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A developer-friendly assistant that blends the certainty of a classical linter (flake8) with the context-aware insights of a generative AI engine. It helps teams catch both surface-level issues (formatting, syntax, unused imports) and deeper problems (edge-case logic, complexity, security concerns), then proposes clear, runnable refactors.

---

## Table of Contents

- [Why this exists](#why-this-exists)
- [Highlights](#highlights)
- [Features](#features)
- [Demo](#demo)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Example review snippet](#example-review-snippet)
- [Configuration](#configuration)
- [Development & Contributing](#development--contributing)
- [Roadmap](#roadmap)
- [License](#license)
- [Contact & Credits](#contact--credits)

---

## Why this exists

Static linters are excellent at finding formatting and syntax issues but cannot understand intent. LLM-only reviewers can provide high-level suggestions but sometimes hallucinate or miss specific, deterministic issues. This project pairs both approaches to get the best of each: deterministic, reproducible diagnostics from flake8 plus human-like, contextual guidance from an AI review engine.

---

## Highlights

- Mathematical Certainty: subprocess-driven flake8 runs guarantee zero hallucinations for formatting, unused imports, and syntax errors.
- Deep Semantic Understanding: the AI engine focuses on algorithmic correctness, complexity, API misuse, and security-sensitive patterns.
- Interactive Dashboard: a Streamlit app shows linter output, AI commentary, and diff-style refactors so you can review and accept changes quickly.

---

## Features

- Side-by-side comparison: flake8 diagnostics vs. AI-generated review.
- Actionable suggestions: suggested code patches and rationale.
- Refactor previews: inline diffs and suggested code replacements.
- Exportable reports: save an HTML/Markdown review summary for PRs or audits.
- Pluggable AI backends: configure Gemini or another LLM provider via environment variables.

---

## Demo

A short GIF or screenshot helps visitors quickly understand the UI. Replace the placeholder below with a real recording of the Streamlit app (recommended size 800×450).

![Demo placeholder](docs/demo-placeholder.gif)

---

## Quickstart

Clone the repo and run locally:

```bash
git clone https://github.com/lovey7768/AI-Python-Code-Review-Assistant.git
cd AI-Python-Code-Review-Assistant
python -m venv .venv
source .venv/bin/activate  # macOS / Linux
.venv\\Scripts\\activate     # Windows (PowerShell)

pip install -r requirements.txt

# Run the Streamlit app
streamlit run app.py
```

Notes:
- The project targets Python 3.10+. If you don't have a Gemini credential, the AI review will fall back to a configured provider or run in a limited demo mode.
- Configure AI credentials via environment variables (see `config.example.env` or the repo docs if present).

---

## Usage

1. Open the Streamlit UI in your browser (usually http://localhost:8501).
2. Paste or upload Python files or point the tool at a local repository path.
3. Inspect flake8 warnings and AI notes in the two panes.
4. Accept, copy, or export suggested changes.

---

## Example review snippet

Below is an example of the kind of suggestions the AI might produce for a function using a mutable default argument:

```python
# Before
def add_item(item, collection=[]):
    collection.append(item)
    return collection

# AI suggestion
def add_item(item, collection=None):
    if collection is None:
        collection = []
    collection.append(item)
    return collection
```

Rationale: mutable default values are shared across function calls which can cause surprising behavior. The AI explains the risk and provides a safe refactor.

---

## Configuration

- requirements.txt contains the runtime dependencies. Pin your AI SDK and Streamlit versions for reproducible behavior.
- Add your API keys to environment variables such as GEMINI_API_KEY (or `OPENAI_API_KEY` if you adapt to another provider).

---

## Development & Contributing

We welcome contributions! A good first step is opening an issue describing the feature or bug. When submitting a PR:

- Include tests for new behavior where appropriate.
- Keep changes focused and document UI changes with screenshots or GIFs.
- Run `flake8` before opening a PR.

See CONTRIBUTING.md (if present) for more details.

---

## Roadmap

- Add automatic patch application and PR creation for suggestions.
- Add multi-file analysis with cross-file dataflow checks.
- Support multiple AI backends with a plugin-style adapter.
- CI integration to run hybrid reviews on every PR.

---

## License

MIT — see LICENSE for details.

---

## Contact & Credits

Created by lovey7768 — contributions and feedback welcome. Open an issue or pull request to get started.

If you want, I can also add a demo GIF, CI integration, or an example repository to showcase the assistant in a follow-up change.