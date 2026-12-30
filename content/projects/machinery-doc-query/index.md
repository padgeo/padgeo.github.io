+++
title = "machinery-doc-query"
description = "Ask machinery manuals questions in plain language, from a CLI or a web page, and get step-by-step procedures with their warnings and page citations."
weight = 1

[extra]
image = "preview.jpg"
tags = ["Rust", "RAG", "Axum", "Qdrant", "Azure OpenAI", "llama.cpp"]
repo = "https://github.com/padgeo/machinery-doc-query"
+++

Machinery manuals are long PDFs, and the answer to "how do I drain the boiler?"
is usually a procedure spread across pages, with warnings that matter.
`machinery-doc-query` ingests a folder of manuals into a local
[Qdrant](https://qdrant.tech) vector database and answers questions with
numbered steps, the warnings that belong to each step, and the exact pages they
came from. Use it from the command line, or run `serve` to ask from a web page.

<figure>
  <img src="web-answer.png" alt="The web page answering a question: two numbered steps, each with its warning in a highlighted box, and the cited manual pages as links">
  <figcaption>The web interface. The answer is an example about the project's test manuals.</figcaption>
</figure>

```bash
machinery-doc-query ingest --input-dir ./manuals
machinery-doc-query query "How do I drain the boiler?"
machinery-doc-query serve --docs-dir ./manuals
```

## Answers you can check

- **Every step is cited.** Citation numbers point at a list of manual pages.
  Citations that point at no retrieved passage are dropped, and a step left
  without a source is marked `[no source]` so the reader knows to verify it.
- **Warnings are enforced, not just requested.** The model is told to copy every
  WARNING, CAUTION and DANGER into the step it applies to. The program then
  checks: a warning in a cited passage that no citing step carries is added back
  in the manual's own words, and a warning cut off at a passage boundary is
  completed from the next passage.
- **Suspect text is flagged.** A warning whose sentences don't appear in the
  retrieved passages, because the model reworded or invented it, is marked
  `[check the manual]`. So is a step number copied from the manual that may not
  match the answer's own numbering.
- **Only the manuals are used.** The model sees only the retrieved passages and
  replies through a structured-output schema. If the passages don't cover the
  question, it answers `Unable to answer: …` with a reason. If nothing was
  retrieved, the model isn't called at all.

## A web interface for the workshop

`serve` starts an Axum web server with server-rendered Askama templates and
htmx. htmx is built into the binary, so the page makes no outside requests, and
it works without JavaScript too.

- **Sources open the PDF at the cited page**, and a step can show its own figure
  from the manual, cropped from a page rendered in Rust with
  [hayro](https://github.com/LaurenzV/hayro). Buttons a manual prints as
  pictures, such as ON/OFF, are shown as those pictures inside the step.
- **Checklists.** Tick off steps as you work through a procedure.
- **Add manuals from the browser.** Uploads are checked to be real PDFs,
  saved under safe file names and ingested straight into the collection.
- **Incident reports with human review.** A technician can report a problem at a
  step. Drafts are reviewed and approved before they appear, and an approved
  report shows up alongside later answers that cite the same page. The model
  never sees a report, so a report can't change the steps or remove a warning.
- **A status page** runs the same health checks as the `doctor` command, on
  demand.

## Cloud or fully local

The models run in Azure OpenAI, or for free on your own machine through any
OpenAI-compatible server. The README documents a tested setup with llama.cpp,
llama-swap, Qwen3.6-35B-A3B for answers and Qwen3-Embedding for search, on a
laptop with integrated graphics. With the local setup, manuals and questions
never leave the machine.

## Built to scale and fail safely

- PDF extraction is bounded to one file per CPU core: on 240 PDFs of 4.5 MB,
  that cut peak memory from 1.3 GB to 348 MB while running faster.
- Embeddings are generated and stored in batches with deterministic point IDs,
  so re-running ingest updates in place and a failure keeps all earlier batches.
- Requests have timeouts and retries for transport errors, while errors a retry
  can't fix fail immediately. Web questions have their own time limit.
- Rebuilding a collection embeds the first batch *before* deleting the old one,
  so a bad key or an outage never leaves you with an empty database.
- One unreadable PDF doesn't stop a run: each file is reported as succeeded,
  skipped or failed.

## Stack

Rust (2024 edition) with Tokio, clap, Axum, Askama, htmx, `pdf-extract`,
hayro for page rendering, `async-openai` for Azure OpenAI or a local model,
and `qdrant-client`. Tested with wiremock for the APIs, testcontainers for a
real Qdrant instance, and end-to-end tests for the CLI, the web server and the
web pages.
