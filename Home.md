# FEA Knowledge Base Pipeline — Wiki

This Wiki documents the architecture, design decisions, and reusable modules behind the FEA Knowledge Base Pipeline.

## What This Project Does

An automated system that builds a comprehensive Finite Element Method (FEM) guideline by continuously searching academic sources, extracting knowledge with LLMs, and synthesizing it into a LaTeX document.

## Core Reusable Modules

This project contains two standalone modules that solve common LLM integration problems:

| Module | Problem It Solves | Wiki Page |
|--------|-------------------|-----------|
| `llm_parser.py` | LLMs return malformed JSON | [The JSON Parsing Problem](The-JSON-Parsing-Problem) |
| `llms_response_extractor.py` | APIs return text in different locations | [The Response Extraction Problem](The-Response-Extraction-Problem) |

## Quick Navigation

- **[Architecture Overview](Architecture-Overview)** — How the modules work together
- **[Troubleshooting Guide](Troubleshooting-Guide)** — Common errors and fixes
- **[Design Decisions & Audits](Design-Decisions-&-Audits)** — Why we made these choices

## Repository Structure

```
.
├── llms_response_extractor.py  # API response text extraction
├── llm_parser.py               # LLM JSON output parsing
├── pipeline.py                 # Main orchestration
├── config.yaml                 # Configuration
├── requirements.txt            # Dependencies
└── .github/workflows/
    └── FEA-pipeline.yml        # GitHub Actions automation
```

## Getting Started

See the [README](../) for setup instructions. This Wiki focuses on the architectural and educational aspects of the project.