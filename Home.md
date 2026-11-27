<div align="center">

<img src="https://raw.githubusercontent.com/Jajaho/zotero-citation-graph/main/addon/content/icons/logo.svg" width="110" height="110" alt="Citation Graph for Zotero">

# Citation Graph for Zotero

**A force-directed citation graph for your Zotero library: offline by default, FOSS, and native to Zotero.**

[![Release](https://img.shields.io/github/v/release/Jajaho/zotero-citation-graph)](https://github.com/Jajaho/zotero-citation-graph/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Jajaho/zotero-citation-graph/total)](https://github.com/Jajaho/zotero-citation-graph/releases)
[![Zotero 10+](https://img.shields.io/badge/Zotero-10+-CC2936)](https://www.zotero.org/download/)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](https://github.com/Jajaho/zotero-citation-graph/blob/main/LICENSE)

<img src="https://raw.githubusercontent.com/Jajaho/zotero-citation-graph/main/docs/media/trailer-studio.gif" width="880" alt="A Zotero collection's citation graph rising out of the Zotero window, then zooming in, lighting up one paper's citations, and listing the works the collection cites but does not hold">

</div>

This wiki goes into more depth than the README. It explains how the plugin finds citations and what it does and doesn't send over the network. The README is still the place to start, and the design notes and benchmarks live in the repository. Every document is linked below.

## Get started

1. Download the `.XPI` from the [latest release](https://github.com/Jajaho/zotero-citation-graph/releases/latest).
2. In Zotero: **Tools → Plugins → ⚙️ → Install Plugin from File…**
3. Right-click a collection, or a selection of items, and choose **View Citation Graph**.

The full walkthrough, with GIFs, is in the README:

| | |
|---|---|
| [Features](https://github.com/Jajaho/zotero-citation-graph#features) | What the plugin does |
| [Requirements](https://github.com/Jajaho/zotero-citation-graph#requirements) | Zotero version, and when it needs a network |
| [Installation](https://github.com/Jajaho/zotero-citation-graph#installation-for-users) | Installing, updating, uninstalling |
| [Getting Started](https://github.com/Jajaho/zotero-citation-graph#getting-started) | Building a graph, choosing its sources, isolating nodes, group pins |
| [Known limitations](https://github.com/Jajaho/zotero-citation-graph#known-limitations) | What it can't do yet |

## How it works

| Page | What it covers |
|---|---|
| 📖 [Offline Referencing Strategies](Offline-Referencing-Strategies) | The five ways the plugin reads citations out of your PDFs, what each one catches and how sure it is |
| 🔒 [Privacy and Network Use](Privacy-and-Network-Use) | What stays on your machine (everything, by default) and what goes to OpenAlex when you turn it on |
| 👻 [External references](https://github.com/Jajaho/zotero-citation-graph/blob/main/docs/external-references.md) | Design note on outside references: naming them, counting citations, adding them to Zotero, caching |

## Contribute

| Document | What it covers |
|---|---|
| 🤝 [CONTRIBUTING.md](https://github.com/Jajaho/zotero-citation-graph/blob/main/CONTRIBUTING.md) | What contributions are welcome, and which branch work happens on |
| 🌍 [Translations](https://github.com/Jajaho/zotero-citation-graph/blob/main/CONTRIBUTING.md#translations) | Adding a language: one text file and a one-word edit, no code needed |
| 🛠️ [Development guide](https://github.com/Jajaho/zotero-citation-graph/blob/main/docs/development.md) | Building from source, the graph tab's parts, design notes worth knowing before editing, tests |
| 🧩 [Strategy interface](https://github.com/Jajaho/zotero-citation-graph/blob/main/addon/citation-graph/README.md) | How the edge strategies plug in, and how to add a new one |
| 🏗️ [Building from Source](https://github.com/Jajaho/zotero-citation-graph#building-from-source) | The short version, in the README |

## Benchmarks

| Document | What it covers |
|---|---|
| 🎯 [Referencing benchmark](https://github.com/Jajaho/zotero-citation-graph/blob/main/tools/bench/referencing/README.md) | How the strategies' accuracy is measured against a known answer key |
| 📊 [Citation accuracy report](https://github.com/Jajaho/zotero-citation-graph/blob/main/tools/bench/referencing/REPORT.md) | The latest standing, per strategy |
| 📚 [Benchmark collection](https://github.com/Jajaho/zotero-citation-graph/blob/main/tools/bench/referencing/COLLECTION.md) | What is in the ground-truth collection and why, plus the defects it turned up |
| ⏱️ [Rendering benchmark](https://github.com/Jajaho/zotero-citation-graph/blob/main/tools/bench/rendering/README.md) | How drawing cost is measured on the real graph page |
| 📈 [Rendering performance](https://github.com/Jajaho/zotero-citation-graph/blob/main/docs/performance.md) | The latest frame-cost and settle-time numbers |

## Licence

Citation Graph for Zotero is licensed under the [GNU AGPL v3.0 or later](https://github.com/Jajaho/zotero-citation-graph/blob/main/LICENSE). The code and data it bundles or relies on are credited in [THIRD-PARTY-NOTICES.md](https://github.com/Jajaho/zotero-citation-graph/blob/main/addon/THIRD-PARTY-NOTICES.md).

## Help and feedback

- 🐛 Found a bug or have an idea? [Open an issue](https://github.com/Jajaho/zotero-citation-graph/issues/new).
- 📦 What changed in each version: [Releases](https://github.com/Jajaho/zotero-citation-graph/releases).
