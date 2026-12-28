# BioPaperViz

**Turn a paper into a biological illustration you can check and edit.** Give `$biopaperviz` a DOI, PMID or manuscript and specify the question or experiment you want to show.

[日本語ガイド](README.ja.md) · [Skill instructions](skills/biopaperviz/SKILL.md)

## Example · From mouse brain vessels to the astrocyte endfoot proteome

![Isolation of mouse brain vessels, separation of perivascular astrocyte endfeet and proteomic analysis of three fractions](examples/pv-aef.png)

This AI-assisted schematic summarizes the study’s STAR Methods and Figs. 1–4. Panel **a** shows vessels with attached endfeet (B0). In **b**, the mesh retains the stripped vessels (B1) while detached endfeet pass through for purification. Panel **c** shows the three samples analyzed separately by mass spectrometry. The spectrum is illustrative.

### Original research article

**[Heterogeneity of perivascular astrocyte endfeet depending on vascular regions in the mouse brain](https://doi.org/10.1016/j.isci.2023.108010)**

Takeshi Kameyama, Muneaki Miyata, Hajime Shiotani, Jun Adachi, Soichiro Kakuta, Yasuo Uchiyama, Kiyohito Mizutani & Yoshimi Takai. *iScience* **26**(10), 108010 (2023).

[DOI 10.1016/j.isci.2023.108010](https://doi.org/10.1016/j.isci.2023.108010) · [PubMed 37829206](https://pubmed.ncbi.nlm.nih.gov/37829206/) · [PMC10565786](https://pmc.ncbi.nlm.nih.gov/articles/PMC10565786/)

### Try it

```text
$biopaperviz
10.1016/j.isci.2023.108010
Draw the methods in a Nature Reviews–inspired style.
```

For a closer match to the example, add the following instructions.

> Draw a three-panel methods figure covering vessel isolation, endfoot purification and proteomics. Distinguish the material retained on the mesh from the flow-through. Label the three samples analyzed by mass spectrometry in English using Helvetica.

## Install

BioPaperViz is a set of instructions for a skill-compatible assistant. It runs through the host's tools. No package installation or API key is required by the skill itself.

1. [Download the repository](https://github.com/kameluke/BioPaperViz/archive/refs/heads/main.zip) and extract it.
2. Review [the skill folder](skills/biopaperviz). In a Codex project, copy the entire `biopaperviz` folder to `.agents/skills/biopaperviz`. For personal use across projects, use `~/.agents/skills/biopaperviz`. Keep the folder name lowercase.
3. Start a new conversation and invoke `$biopaperviz`. If your client supports skill uploads, import the skill folder in the format it requests. Otherwise, attach `SKILL.md` and ask the assistant to follow it for that conversation.

## Usage

Invoke `$biopaperviz` with the paper identifier or attachment. Specify the intended audience, figure type, key comparison, label language and output formats.

## What to expect

- **Evidence check.** Trace claims to figures and Methods. Provide the PDF when full text is inaccessible. Review all experimental labels yourself before use.
- **Hybrid artwork.** Generate unlabelled raster illustrations and add vector text, arrows and rules. The default targets are a self-contained SVG, PDF and 600 dpi PNG. Embedded raster detail depends on the source resolution.
- **Requirements.** Image generation, file creation, a vector layout tool and installed fonts determine which exports are possible. Helvetica is preferred and is not included. Use a suitable fallback when needed. This repository contains a workflow, not a standalone renderer. Results vary with tools and prompts.

## Acknowledgements

Inspired by the planning and visual review workflow of [PaperVizAgent (PaperBanana)](https://github.com/google-research/papervizagent). BioPaperViz is independently written for life-science illustration. It includes no upstream code, model weights or datasets and has no affiliation with Google Research or any journal.

## Support BioPaperViz

If BioPaperViz helped you explain your research, you can support its development with a coffee.

[![Ko-fi](assets/ko-fi.svg)](https://ko-fi.com/R5R01LNAG4)  [![Buy Me a Coffee](assets/buy-me-a-coffee.svg)](https://www.buymeacoffee.com/takeshikamel)
