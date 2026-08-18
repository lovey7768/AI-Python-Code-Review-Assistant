# AI-Python-Code-Review-Assistant
An intelligent, dual-engine code analysis assistant
# ⚡ AI Python Code Review Assistant

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B.svg)](https://streamlit.io/)
[![AI Engine](https://img.shields.io/badge/Gemini_2.5_Flash-Google_GenAI_SDK-orange.svg)](https://aistudio.google.com/)
[![Static Linter](https://img.shields.io/badge/Linter-flake8-yellowgreen.svg)](https://flake8.pycqa.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An intelligent, dual-engine code analysis assistant that blends **deterministic static analysis (`flake8`)** with **semantic generative AI (`Gemini 2.5 Flash`)**. The tool automates code reviews by flagging PEP 8 formatting violations, catching logical bugs, assessing asymptotic time/space complexity ($O(n)$), identifying security vulnerabilities, and delivering refactored, production-ready code with type annotations.

---

## 🎯 Motivation & Engineering Highlights

Traditional linters only flag surface syntax issues without understanding context or logic, while pure LLM reviewers can hallucinate style rules or miss precise indentation errors. This system combines both approaches into a unified pipeline:

- **Mathematical Certainty:** Subprocess-driven `flake8` execution guarantees zero hallucinations for PEP 8, unused imports, and syntax tokens.
- **Deep Semantic Understanding:** Gemini 2.5 Flash reviews edge-case logic, algorithmic complexity, design patterns, and security risks (e.g., mutable default arguments, injection risks, unhandled exceptions).
- **Interactive UI:** Built with **Streamlit** to provide a real-time side-by-side comparison of linter outputs and generated refactors.

---

## ⚙️ System Architecture & Workflow

```text
┌───────────────────────────────────────────────────────────────┐
│                       User Python Code                        │
└───────────────────────────────┬───────────────────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
┌───────────────────────────────┐       ┌───────────────────────────────┐
│   Static Analysis (flake8)    │       │    Semantic AI (Gemini API)   │
├───────────────────────────────┤       ├───────────────────────────────┤
│ • Syntax errors               │       │ • Logic bugs & edge cases     │
│ • PEP 8 formatting rules      │       │ • Time/Space complexity ($O$) │
│ • Unused variables / imports  │       │ • Security vulnerabilities    │
│ • Subprocess isolation        │       │ • Idiomatic refactoring       │
└───────────────┬───────────────┘       └───────────────┬───────────────┘
                │                                       │
                └───────────────────────┬───────────────┘
                                        ▼
                        ┌───────────────────────────────┐
                        │      Streamlit Dashboard      │
                        │ (Interactive Diff & Feedback) │
                        └───────────────────────────────┘
