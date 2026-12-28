# BioPaperViz

**Turn a paper into a biological illustration you can check and edit.** Give `$paper-viz` a DOI, PMID or manuscript and specify the question or experiment you want to show.

[日本語ガイド](README.ja.md) · [Skill instructions](skills/paper-viz/SKILL.md)

## Install

BioPaperViz is a set of instructions for a skill-compatible assistant. It runs through the host's tools. No package installation or API key is required by the skill itself.

1. [Download the repository](https://github.com/kameluke/BioPaperViz/archive/refs/heads/main.zip) and extract it.
2. Review [the skill folder](skills/paper-viz). In a Codex project, copy the entire `paper-viz` folder to `.agents/skills/paper-viz`. For personal use across projects, use `~/.agents/skills/paper-viz`. Keep the folder name, including its hyphen.
3. Start a new conversation and invoke `$paper-viz`. If your client supports skill uploads, import the skill folder in the format it requests. Otherwise, attach `SKILL.md` and ask the assistant to follow it for that conversation.

## Usage

Invoke `$paper-viz` with the paper identifier or attachment. Specify the intended audience, figure type, key comparison, label language and output formats.

## What to expect

- **Evidence check.** Trace claims to figures and Methods. Provide the PDF when full text is inaccessible. Review all experimental labels yourself before use.
- **Hybrid artwork.** Generate unlabelled raster illustrations and add vector text, arrows and rules. The default targets are a self-contained SVG, PDF and 600 dpi PNG. Embedded raster detail depends on the source resolution.
- **Requirements.** Image generation, file creation, a vector layout tool and installed fonts determine which exports are possible. Helvetica is preferred and is not included. Use a suitable fallback when needed. This repository contains a workflow, not a standalone renderer. Results vary with tools and prompts.

## Acknowledgements

Inspired by the planning and visual review workflow of [PaperVizAgent (PaperBanana)](https://github.com/google-research/papervizagent). BioPaperViz is independently written for life-science illustration. It includes no upstream code, model weights or datasets and has no affiliation with Google Research or any journal.
