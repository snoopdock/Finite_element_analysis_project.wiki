# FEA Knowledge Base Pipeline — Wiki

Welcome to the architectural and educational wiki for the FEA Knowledge Base Pipeline. 

## What This Project Does

This repository contains an automated system that builds a comprehensive Finite Element Method (FEM) guideline by continuously searching academic sources (arXiv, Wikipedia), extracting knowledge using Large Language Models (Cloudflare Workers AI), and synthesizing it into a LaTeX document.

While the end goal is an FEM textbook, the true engineering value of this repository lies in **two standalone, reusable modules** that solve the most common and frustrating problems in LLM application development.
## Wiki Entries
[Architecture Overview](Architecture-Overview)

## The Core Reusable Modules

Building LLM-powered applications involves two distinct data transformation problems. This project provides robust, audited solutions for both:

| Module | Problem It Solves | Deep Dive |
|--------|-------------------|-----------|
| `llm_parser.py` | LLMs return malformed JSON (fences, single quotes, truncation, comments). | [The JSON Parsing Problem](The-JSON-Parsing-Problem) |
| `llms_response_extractor.py` | Provider APIs return the generated text in unpredictable, nested locations. | [The Response Extraction Problem](The-Response-Extraction-Problem) |

## Wiki Navigation

*   **[The JSON Parsing Problem](The-JSON-Parsing-Problem)** — How to handle malformed LLM output using a multi-strategy parsing cascade and error-feedback retries.
*   **[The Response Extraction Problem](The-Response-Extraction-Problem)** — How to reliably extract text from unpredictable API response envelopes across different providers.
*   **[Architecture Overview](Architecture-Overview)** — How the transport layer, content layer, and pipeline phases work together.
*   **[Troubleshooting Guide](Troubleshooting-Guide)** — Common errors, root causes, and fixes based on real-world execution logs.
*   **[Design Decisions & Audits](Design-Decisions-&-Audits)** — The results of our code audits against academic literature and industrial best practices.

## Foundational Literature & References

The architecture of the parsing and extraction modules is heavily informed by academic research on LLM self-correction and industrial best practices for constrained generation. 

**Academic Papers:**
*   [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) (Madaan et al., NeurIPS 2023) — *Basis for feeding specific parser errors back to the LLM during retry.*
*   [Let Me Speak Freely? Impact of Format Restrictions on LLMs](https://arxiv.org/abs/2404.14394) (2024) — *Demonstrates that strict JSON formatting degrades reasoning, justifying our content-agnostic parser.*
*   [CRITIC: LLMs Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) (Gou et al., ICLR 2024) — *Inspiration for tool-augmented self-correction in our repair phase.*
*   [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) (Shinn et al., NeurIPS 2023) — *Foundational concepts for verbal self-reflection without weight updates.*
*   [Efficient Guided Generation for LLMs](https://arxiv.org/abs/2307.09702) (2023) — *The theory behind finite-state machine constrained decoding (implemented in tools like Outlines).*

**Libraries & Industry Standards:**
*   [Instructor](https://github.com/jxnl/instructor) — *Pydantic-based structured output extraction with retry logic.*
*   [Outlines](https://github.com/dottxt-ai/outlines) — *Constrained decoding using regex and grammars.*
*   [SGLang](https://github.com/sgl-project/sglang) — *Structured generation language and RadixAttention.*
*   [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) — *Industry standard for JSON schema enforcement.*

## Repository Structure

```text
.
├── llms_response_extractor.py  # API response text extraction (Transport Layer)
├── llm_parser.py               # LLM JSON output parsing (Content Layer)
├── pipeline.py                 # Main orchestration (4-phase pipeline)
├── config.yaml                 # Budget, model, and phase configuration
├── requirements.txt            # Python dependencies
└── .github/workflows/
    └── FEA-pipeline.yml        # GitHub Actions automation (Cron/Manual)
```

## Getting Started

For installation, secret configuration (`CLOUDFLARE_API_TOKEN`), and execution instructions, please refer to the **[README.md](../)** in the root of the repository. This Wiki focuses strictly on the architectural, educational, and debugging aspects of the system.