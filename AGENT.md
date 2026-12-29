# Writing for Hamidreza Mohaqeq’s blog

Use this guide when writing or revising articles in `content/posts/`. Start with [About](content/about.md)
and one post close to the subject. The reader should come away able to try something, inspect the
evidence or explain why a result surprised the author.

When asking a writing assistant to work on a post, point it to `AGENT.md` explicitly.

## Find the story in the work

Before drafting, pick one detail you can verify in the author's notes, a source file, a demo or a
research report. Write down what the reader might expect and what actually happens. If the two differ,
you probably have an opening.

| Kind of post | Example to read | What to borrow |
|---|---|---|
| Project | [Kotlin ray tracer](content/posts/2023-09-kotlin-raytracer.md) | Start with the ground in the picture. Explain why a sphere is enough to draw it. |
| Walkthrough | [Local RAG](content/posts/2025-12-local-rag.md) | Follow one question from the PDF to the answer. Return to the same passage when explaining failures. |
| Interface | [Berth planner](content/posts/2026-01-berthing-schedule.md) | Give the reader a scheduling problem before explaining the drag handler. |
| Tutorial | [Pygame Zero](content/posts/2026-01-pygame-zero-tutorial.md) | Change one number, predict the effect and try it. Explain what to watch for. |
| Tool | [Architecture auditor](content/posts/2026-05-architectural-pattern-auditor.md) | Show the import that makes the directory names worth questioning. |
| Experiment | [Context notation](content/posts/2026-11-agents-already-read-the-code.md) | Explain why two perfect scores left the main question open. |
| Follow-up | [Coding agents and bad examples](content/posts/2026-11-agents-repeat-the-wrong-precedent.md) | Show how reusing one variable broke a rule before presenting the aggregate results. |

Use the reasoning behind these openings. Give the new article its own structure and language.

## Write in the author's voice

- Use “I” for work, observations and opinions supported by the author's notes or project record.
  Never invent a memory, motivation or result. If a detail is missing, ask the author or leave it out.
  Use “you” when the reader can try something. Label hypothetical examples clearly.
- Prefer plain English and natural contractions. Match the spelling in the existing posts.
  Keep identifiers, commands, UI labels and quotations exactly as they appear in the source.
- Put the interesting detail in the first few lines. Cut broad claims about the industry and
  introductory paragraphs that could belong to any project.
- Let headings answer questions raised by the preceding paragraphs. Use a table for comparisons,
  a list for steps and prose for the reasoning. Skip sections that have nothing specific to say.
- Read the draft aloud beside the previous post. Cut repeated openings, stock transitions and
  conclusions that merely repeat the summary. End where the work leads, perhaps with a limitation,
  a useful command or an experiment the author still wants to run.

For example, replace “The component provides intuitive scheduling capabilities” with a specific
observation a reader can check in the demo. “Drag the bottom edge down an hour. The ship leaves an
hour later and its arrival time stays put.”

## Use older sources carefully

Quotations are optional. When a definition or historical observation helps explain the example,
prefer a short passage published before **1 January 2022**, ideally in an archived Wikipedia
revision. One well-chosen quotation usually suffices.

1. On Wikipedia, open the page history, select a revision dated before the cutoff and check the
   wording in that revision. Save its permanent link, including the numeric `oldid`. For other
   websites, check the text against a dated edition or archived copy. If you cannot verify the
   wording and date, leave the quotation out.
2. Quote only the words you need. Use quotation marks or a Markdown blockquote, name the source
   and link directly to the revision. Credit the original speaker or writer if the article quotes
   someone else. Use a footnote when the quotation would interrupt a walkthrough.
3. Explain how the passage relates to the work. Leave it out if it adds nothing. Write the rest
   in fresh prose and cite borrowed ideas. Never splice unattributed sentences into the author's account.

Use the project's own code, release or report for implementation details. An old reference can explain
parallel rendering. Only the renderer can tell you whether it schedules a row, a pixel or a sample.

## Make the evidence easy to inspect

- Link the repository and, where useful, the exact file, commit or release. Check the version that
  matches the post. Distinguish the published release from later changes on the default branch.
- Give runnable commands, prerequisites and expected output. Say which directory to run them in.
  Keep code excerpts short enough that the reader can see the point.
- For experiments, state the question, baseline, unit of measurement and success criteria. Show
  counts alongside percentages. Account for exclusions, repeats and missing measurements. Separate
  planned analyses from follow-up checks and report negative results.
  Limit conclusions to the projects and models tested.
- Preserve dated corrections. For a follow-up, link to the earlier post and add a return link there
  when the earlier post is in scope. Describe the roles of tools and reviewers accurately.

## Prepare and review the post

Use `content/posts/YYYY-MM-short-slug.md` and the existing Hugo front matter.

```yaml
---
title: "A specific title that names the problem or finding"
date: YYYY-MM-DD
tags: [topic, project]
summary: "One or two sentences giving the reader a concrete reason to open the post."
---
```

Replace the placeholders and reuse relevant tags. Start the body below the front matter. Hugo renders
the title, so omit the `#` heading. Use `##` for sections and language labels on fenced code.
Preserve the URL, date and tags of an existing post unless the author asks to change them.

### Final checks

- [ ] Check the title and summary against the conclusion. Verify arithmetic, names, quotations,
      commands and links.
- [ ] Before sharing or publishing, inspect prose, code, terminal output and screenshots for
      credentials, private notes, personal paths, email addresses and confidential employer or
      client details. Remove sensitive material or substitute clearly labelled examples.
- [ ] For an authorised Claude Code review, check which account will receive the draft. Share only
      the approved material. Request a read-only review for contradictions, unclear numbers,
      unsupported claims and repetitive phrasing. Check suggestions against the sources and ask
      for another pass after substantial revisions.
- [ ] From the repository root, run `git diff --check` and inspect new, untracked files separately.
      Use the Hugo Extended version in [the deployment workflow](.github/workflows/hugo.yml).
      If `themes/PaperMod` is empty, run `git submodule update --init --recursive themes/PaperMod`
      to fetch the pinned theme. Build with `hugo --minify`.
- [ ] Inspect the article under `public/posts/<slug>/index.html` and its entry in `public/posts/index.xml`.
      Check tables, code, footnotes and internal links. When editing this guide, confirm that
      `public/` contains neither a copy of `AGENT.md` nor a page with the guide's title.
- [ ] Tell the author what changed, which checks ran and what remains unverified.
