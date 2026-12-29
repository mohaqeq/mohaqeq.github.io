---
title: "A fully local RAG service with Kotlin, Ktor, Ollama and pgvector"
date: 2025-12-03
tags: [kotlin, ktor, llm, rag, postgres]
summary: "A walk through a PDF upload and a search, including why I ask Ollama to rewrite the question five ways and still keep the original."
---

Suppose I ask a PDF, “How much notice do I have to give?” Somewhere on page 37 there's a paragraph headed
*Termination of the agreement*. I'd like that paragraph to turn up even if the word *notice* never does.

I wrote [local-rag](https://github.com/mohaqeq/local-rag) in Kotlin so I could ask questions about private
PDFs on my own machine. Ollama runs `mxbai-embed-large` to turn text into vectors and `qwen3` to
answer questions. The interesting part for me was how to get the right bit of page 37 into the prompt.

## A round trip through the API

With Java 17 or later and Docker Compose installed, run these from the project directory. On the first run,
give Ollama time to download the models. You can follow along with `docker logs -f local-rag-ollama-setup`.

```bash
docker compose --profile ollama up -d
./gradlew run
```

In another terminal, with a PDF of your own, you can now try both Ktor routes.

```bash
curl -X POST http://localhost:8080/embed -F "file=@document.pdf"

curl -X POST http://localhost:8080/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"How much notice do I have to give?"}'
```

If you already run Ollama locally, `docker compose up -d` starts just the database. Check `ollamaBaseUrl`
in `src/main/resources/application.yaml`. That's where the service sends text for embedding and generation,
so the choice of host matters for private documents.

## What goes into Postgres

On upload, PDFBox extracts the text. By default I take 7,500 characters at a time and repeat the last 100
at the start of the next chunk. That gives a short sentence cut in two at the boundary a chance to survive
intact. Both numbers are in the YAML file, along with the model names. For larger PDFs it's worth
checking the request timeouts and the upload directory (`./.temp` by default) while you're there.

I store each chunk alongside its vector in PostgreSQL. With pgvector I can order the rows by
[L2 distance](https://github.com/pgvector/pgvector#querying) in SQL and inspect the paragraphs that came
back. That's handy when an answer looks odd.

## Why keep the original question?

My [query service](https://github.com/mohaqeq/local-rag/blob/HEAD/src/main/kotlin/services/QueryService.kt)
asks `qwen3` to rephrase the question five ways.[^expansion] One version might mention cancellation,
another a notice period.
Of course, *notice* could also be exactly the word the author used. I keep the original at the head of the
list, and if the call to expand it fails, I can still search with that.

I embed each version and fetch the three nearest chunks. Six searches can bring back up to 18 hits.
A Kotlin set removes identical passages. That takes care of retrieval. For the generation part of
retrieval-augmented generation (RAG), I send those passages to `qwen3` with my original question.

The service says it couldn't find anything only when the set is empty. That can happen if I haven't
uploaded a PDF yet, or if every database query fails. There's no distance cutoff. A search can return
three paragraphs about parking permits even when I'm asking about a lease. If the answer looks wrong,
the first thing I check is whether the passage on page 37 made it into the set.

[^expansion]: The idea predates Ollama by decades. As the Wikipedia entry on
    [query expansion](https://en.wikipedia.org/w/index.php?oldid=1030725877) puts it, “Automatic methods for
    query expansion were proposed in 1960 by Maron and Kuhns.”
