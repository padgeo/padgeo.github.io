+++
title = "machinery-doc-query"
description = "A Rust CLI that answers plain-language questions about machinery manuals with step-by-step procedures, their safety warnings and page citations."
weight = 1

[extra]
tags = ["Rust", "RAG", "Qdrant", "Azure OpenAI", "Tokio"]
repo = "https://github.com/padgeo/machinery-doc-query"
+++

Machinery manuals are long PDFs, and the answer to "how do I drain the
boiler?" is usually a procedure spread across pages, with warnings that matter.
`machinery-doc-query` ingests a folder of manuals into a local
[Qdrant](https://qdrant.tech) vector database and answers questions with
numbered steps, the warnings that belong to each step, and the exact pages they
came from.

```bash
machinery-doc-query ingest --input-dir ./manuals
machinery-doc-query query "How do I drain the boiler?"
```

```text
Drain the boiler.

1. Open the drain valve. [1]
   WARNING: Scalding water may discharge.
2. Close the drain valve again. [1, 2]
3. Check the seal. [no source]

Sources:
[1] boiler_x200_manual.pdf, page 3
[2] pump_y50_manual.pdf, page 1
```

## Answers you can check

- **Every step is cited.** Citation numbers point at a sources list of manual
  pages. Citations that point at no retrieved passage are dropped, and a step
  left without a source is marked `[no source]` so the reader knows to verify it.
- **Warnings are enforced, not just requested.** The model is told to copy every
  WARNING, CAUTION and DANGER into the step it applies to. The program then
  checks: a warning in a cited passage that no citing step carries is added back
  in the manual's own words, and a warning cut off at a passage boundary is
  completed from the next passage.
- **Only the manuals are used.** The model sees only the retrieved passages and
  replies through a structured-output schema. If the passages don't cover the
  question, it answers `Unable to answer: …` with a reason; if nothing was
  retrieved, the model isn't called at all.

## Built to scale and fail safely

- PDF extraction is bounded to one file per CPU core: on 240 PDFs of 4.5 MB,
  that cut peak memory from 1.3 GB to 348 MB while running faster.
- Embeddings are generated and stored in batches with deterministic point IDs,
  so re-running ingest updates in place and a failure keeps all earlier batches.
- Requests have timeouts and retries for transport errors, while errors a retry
  can't fix fail immediately.
- Rebuilding a collection embeds the first batch *before* deleting the old one,
  so a bad key or an outage never leaves you with an empty database.
- One unreadable PDF doesn't stop a run: each file is reported as succeeded,
  skipped or failed.

## Stack

Rust (2024 edition) with Tokio, clap, `pdf-extract`, `async-openai` against
Azure OpenAI for embeddings and chat, and `qdrant-client`. Tested with wiremock
for the API, testcontainers for a real Qdrant instance, and `assert_cmd` for
end-to-end CLI runs. An offline hash-based provider lets the whole pipeline run
without an API key.
