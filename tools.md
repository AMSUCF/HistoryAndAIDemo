---
layout: default
title: AI Tools for Historians
---

# AI Tools for Historians

A curated list of AI-powered tools relevant to historical research, teaching, and digital humanities. Tools change rapidly—verify current features and pricing before committing to a workflow.

---

## Large Language Models (General Purpose)

| Tool | Strengths for History | Notes |
|---|---|---|
| [Claude](https://claude.ai) | Long context window, strong at document analysis and nuanced reasoning | Free tier available; API access for research projects |
| [ChatGPT](https://chat.openai.com) | Widely adopted, plugin ecosystem, image analysis | Free and paid tiers |
| [Gemini](https://gemini.google.com) | Multimodal input, Google ecosystem integration | Useful for analyzing images of primary sources |
| [Mistral](https://mistral.ai) | Open-weight models, European-based | Good for researchers who need local/private deployment |

### What historians should know

- LLMs generate plausible text, not verified facts. Always cross-reference AI-generated claims against primary and secondary sources.
- Models have knowledge cutoff dates and training biases that can distort historical representation.
- Output quality depends heavily on prompt specificity. See [Prompt Engineering for History](prompts.md).

---

## Research & Analysis Tools

### Document and Text Analysis
- **[Transkribus](https://readcoop.eu/transkribus/)** — AI-powered handwritten text recognition (HTR) for historical manuscripts. Supports training custom models on specific handwriting styles.
- **[Voyant Tools](https://voyant-tools.org/)** — Browser-based text analysis for digital humanities. Useful for word frequency, trends, and corpus exploration.
- **[BookNLP](https://github.com/booknlp/booknlp)** — Natural language processing pipeline for literary and historical texts: character identification, event detection, and more.

### Image and Object Recognition
- **[Google Vision AI](https://cloud.google.com/vision)** — Optical character recognition (OCR) and image labeling. Helpful for digitizing printed historical documents.
- **[IIIF (International Image Interoperability Framework)](https://iiif.io/)** — Not AI itself, but many AI tools integrate with IIIF-compliant image repositories used by archives and libraries.

### Mapping and Spatial Analysis
- **[Machines Reading Maps](https://machines-reading-maps.github.io/)** — AI-driven extraction of text and features from historical maps.
- **[Recogito](https://recogito.pelagios.org/)** — Semantic annotation tool for texts and maps, with AI-assisted named entity recognition.

---

## Writing and Teaching Assistants

- **[Perplexity AI](https://www.perplexity.ai/)** — AI search engine with source citations. Useful for quick literature reviews, though citations must be verified.
- **[Elicit](https://elicit.com/)** — Research assistant that finds and summarizes academic papers. Helpful for historiographic review.
- **[Consensus](https://consensus.app/)** — Searches academic papers and synthesizes findings. Best for questions with empirical research bases.
- **[NotebookLM](https://notebooklm.google.com/)** — Google's AI notebook that can analyze uploaded documents. Useful for working with primary source collections.

---

## Digital Humanities Platforms

- **[Hugging Face](https://huggingface.co/)** — Open-source AI model hub. Historians can find and fine-tune models for text classification, NER, translation, and more.
- **[Dataiku](https://www.dataiku.com/)** — Data science platform with no-code AI features. Academic licenses available.
- **[NLTK](https://www.nltk.org/) / [spaCy](https://spacy.io/)** — Python NLP libraries widely used in digital humanities for text processing and analysis.

---

## Tips for Evaluating AI Tools

1. **Check the training data.** What sources was the model trained on? Whose voices are represented or missing?
2. **Test with known material.** Before trusting a tool with new research, test it on topics where you can verify accuracy.
3. **Consider data privacy.** Uploading unpublished archival material to commercial AI services may raise ethical and legal concerns.
4. **Document your methods.** If you use AI tools in your research pipeline, describe them in your methodology section for transparency and reproducibility.

---

[← Back to Home](index.md)
