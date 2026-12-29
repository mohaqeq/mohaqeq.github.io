---
title: "A fully local RAG service with Kotlin, Ktor, Ollama and pgvector"
date: 2025-12-03
tags: [kotlin, ktor, llm, rag, postgres]
summary: "From PDF upload to answer in my local RAG service, with up to five rewrites of each question, three nearest chunks per search and no distance cutoff."
---

Imagine asking a question about a lease saved as a PDF. “How much notice do I have to give?” The answer
could sit in any part of the text, such as a paragraph on page 37 headed *Termination of the agreement*.
Even if the word *notice* never appears in that paragraph, I want the search to find it.

I wrote [local-rag](https://github.com/mohaqeq/local-rag) in Kotlin to keep my private PDFs on my own
machine. Ollama runs two models locally, `mxbai-embed-large` to turn text into vectors and `qwen3` to
answer questions. The part that interested me was how to get the right bit of page 37 into the prompt.

## One upload and one question

Since the service needs Java 17 or later and Docker Compose, install both, then run these commands from
the project directory. On the first run, a slow start may simply mean that Ollama is still downloading
the models. To follow along, watch `docker logs -f local-rag-ollama-setup`.

```bash
docker compose --profile ollama up -d
./gradlew run
```

In a second terminal, you can now call both Ktor routes with a PDF of your own.

```bash
curl -X POST http://localhost:8080/embed -F "file=@document.pdf"

curl -X POST http://localhost:8080/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"How much notice do I have to give?"}'
```

If you already run Ollama locally, leave off the profile. Then `docker compose up -d` starts just the
database. Before uploading a private document, check `ollamaBaseUrl` in
`src/main/resources/application.yaml`. The host named there receives the text for both embedding and
generation.

## Chunks and vectors in Postgres

On upload, PDFBox extracts the text. By default I take 7,500 characters at a time, repeating the last
100 at the start of the next chunk. This overlap may not save a long sentence, but a short one cut in
two at the boundary gets a chance to survive intact. Both numbers live in the YAML file alongside the
model names. For a large PDF, check the request timeouts and the upload directory (`./.temp` by default)
while you're there.

The text of each chunk and its vector are stored together in PostgreSQL. With pgvector I can order the
rows in SQL by [L2 distance](https://github.com/pgvector/pgvector#querying), so I can inspect the
paragraphs that come back.

## Five rewrites, and the original stays first

My
[query service](https://github.com/mohaqeq/local-rag/blob/HEAD/src/main/kotlin/services/QueryService.kt)
calls `qwen3` to rephrase the question in five different ways. The idea is that I don't always phrase a
question with the words the document uses. The rewrites can range from a version about cancellation to
one about a notice period. However, *notice* could also be exactly the word the author chose. Since the
original might already be the best match, I keep it at the head of the list. If expansion fails, the
search still runs with the original.

For each version I compute a vector and fetch the three nearest chunks. With all five rewrites, the six
searches can return up to 18 hits. A Kotlin set removes duplicate passages. This is where the retrieval part
of retrieval-augmented generation (RAG) ends. For generation, I give `qwen3` the remaining passages and
the question as I wrote it.

An empty set is the only reason the service says it couldn't find anything. That can happen before the
first upload or if every database query fails. Since the search has no distance cutoff, the three
nearest chunks could all be about parking permits. When an answer looks wrong, I first look at the
retrieved passages and check whether the one from page 37 made it into the set.
