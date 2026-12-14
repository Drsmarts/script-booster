# Script Booster

<p align="center">
  <img src="script_booster.png" alt="Script Booster App Icon" width="128" />
</p>

**Local desktop tool for turning raw recordings or reviewed transcripts into structured chapters, speech-ready scripts, study guides, and downstream production packages.**

> **Portfolio Showcase (Documentation Only):** This repository documents the problem, architecture, capabilities, and end-to-end delivery lifecycle of **Script Booster** (v2.1.11). Application source code, binaries, model weights, and private content are intentionally excluded.

---

## The Problem

A raw transcript is rarely ready for teaching, narration, or flashcard creation:
- Long recordings need to be segmented into coherent lessons or chapters before learners or narrators can use them.
- Rewriting transcripts with opaque cloud prompts risks silently losing source identity, upstream review warnings, or original timing.
- Switching between deterministic text cleanup and local neural generation often blurs what was faithfully preserved versus what was AI-rewritten.

## What Was Developed

**Script Booster** is a working local Windows desktop application (GUI + CLI) developed end to end — covering requirements, structured JSON contracts, AI-assisted implementation, UI workflows, local model-library setup, acceptance testing, and Windows packaging.

It operates standalone or as Stage 2 of the five-app offline multilingual learning pipeline, consuming canonical **Raw Script** JSON handoffs and preparing clean assets for narration and card production.

## What the Tool Does

- **Structured Lesson & Chapter Packaging:** Transforms recordings or transcripts into reviewable lesson/chapter packages, speech-ready scripts, study guides, card handoffs, and optional publishing metadata.
- **Interactive Chapter Control:** Provides chapter preview with split, merge, and rename controls, cached transcription, separate source-file pickers, and ambiguity-aware folder import.
- **Contract-Safe Upstream Handoff:** Consumes canonical Raw Script JSON while retaining source identity and upstream review/block status.
- **Explicit Processing Modes:** Keeps the local GGUF / `llama.cpp` neural generation path clearly separated from deterministic, source-preserving passthrough mode.
- **Native Document Exports:** Produces clean local outputs including DOCX and PDF exports via `python-docx` and `PyMuPDF`.

## How It Was Built

- **Stack:** Python, Tkinter/ttk desktop UI and CLI, local ASR and GGUF / `llama.cpp` inference, structured JSON contracts, `PyMuPDF` / `python-docx` exports, and external model-library provisioning for Windows installers.
- **Development Approach:** Product requirements, data contracts, review gates, acceptance tests, and release packaging were defined and owned directly, with AI-assisted coding used for implementation and iterative defect resolution.
- **Verification & Scope Limits:**
  - Backed by automated tests and a clean Windows-user installation check on v2.1.10 (including runtime/model setup and generated thumbnail output); v2.1.11 adds a targeted provisioning fix (not every installer build is rerun on a fresh machine).
  - Deterministic passthrough preserves source text rather than performing generative rewriting, and no unsupported accuracy or copyright-clearance percentage claims are made.
