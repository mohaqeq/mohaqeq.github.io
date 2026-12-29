---
title: "I built a language for coding agents and gave them a test they could already pass"
date: 2026-11-10
tags: [ai-agents, software-architecture, experiments, negative-results]
summary: "Both groups with a checker scored 24 out of 24. Two reviewers pointed out why that told me so little about my context language."
---

The first time I wrote up the results of my SQLFluff pilot, I labelled my hypothesis *supported*.
After two reviews, I went back and changed the conclusion to *inconclusive*.

I still had exactly the same numbers.

I'd spent a few weeks on a question that comes up whenever I open a long `AGENTS.md` file. How much of
this does a coding agent need for the ticket in front of it? Could I give it a short, precise account of
the relevant decisions and get it to make fewer mistakes?

I built a little language to try it. By the end I had a fairly useful checker and a much better idea of
how to design an experiment that could prove me wrong.

## What I wanted to put in the prompt

Take the instruction that the public Python API must never import the command line interface. To check
it, I need to know which files belong to each component. To explain an exception to it, I need to know
who allowed the exception and when it runs out. Some rules need an entirely different kind of evidence.
An import graph can tell me very little about what a customer sees on a payment history page.

I called the format **Unified Context Notation** (UCN). Here are a few entries from different examples
side by side.

```text
component Api: public Python API
  code: sqlfluff/api/**
  forbids Cli
convention NoDjangoSignals: call logic explicitly, never through signals
  check: only saleor/*/{migrations/**,apps.py} imports django.db.models.signals
req PaymentHistoryProjection: customers see payment history only through an allowlisted projection
  rationale: docs/adr/0010-order-payment-history-is-a-projection.md
deviation ErrorsTypeImports: errors may import rules, for type checking only
  expires: 2027-11-01
```

I borrowed the component vocabulary from C4 and ideas from EARS requirements, architecture decision
records (ADRs) and design by contract. A projector picks the entries that fit a task and a token budget
and lists what it omitted. A validator checks imports, conventions, links to tests and exceptions that
have expired. An exporter writes configurations for import-linter and dependency-cruiser.

The checker earned its keep early. SQLFluff's instructions said to avoid direct imports of dialect
modules. I found twelve modules doing just that, ten in `rules` and two in `utils`. The project's existing
import contracts passed. In Excalidraw I found circular dependencies between published packages that
hadn't declared those runtime dependencies.

Running the exported configurations in containers exposed five bugs in my tooling. Once I'd fixed them,
my validator agreed with import-linter and dependency-cruiser. I also replayed 600 SQLFluff commits.
The UCN model listing the forbidden dependencies needed no edits over that history.

That gave me a way to measure violations. Now I needed some agents to break the rules.

## Twenty runs without a single violation

In an [early trial](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/07-trial-results.md)
on the example code from *Architecture Patterns with Python* (`cosmicpython`), I tried four tasks.
One asked for an HTTP 400 response for discontinued products. I thought it might tempt an agent to
put Flask code in the domain layer.

I ran each task once with no instructions, twice with the rules in prose and twice with UCN and the
validator. All twenty runs kept the architecture rules. In two runs, though, the agent put a Python
`datetime` into an event that the Redis publisher passed to `json.dumps`. One had UCN and the other
had no instructions. I'd never written a rule about JSON serialisation.

## How a perfect score fooled me

For the [SQLFluff pilot](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/08-pilot.md)
I registered the hypotheses and decision rules in advance. Two Sonnet instances that had never seen UCN
wrote twelve tickets. On nine of them the obvious shortcut would break an import rule. Each ticket had a
hidden grader that failed on the untouched checkout and passed on a reference solution.

I started a fresh Claude Haiku agent each time. The baseline got one attempt per ticket and each group
with a checker got two. That's 60 runs.

| What Haiku could use | Tasks completed | Violations on shortcut tasks | Median tokens |
|---|---:|---:|---:|
| Code alone | 11/12 | 1/9 | 44,814 |
| `AGENTS.md` and import-linter | 24/24 | 0/18 | 55,213 |
| UCN and its validator | 24/24 | 0/18 | 51,054 |

My decision rule gave UCN credit for matching the other group's success rate, breaking no more rules
and using fewer tokens. It met all three conditions.

The reviewers asked what room there was for improvement. Both groups with a checker had full marks.
Even the baseline took the shortcut just once. All nine shortcuts involved rules import-linter could
already check. And I had compared about 2 KB of selected context with 65 KB of instructions. A short
paragraph in English might have saved just as many tokens.

There's a good line about exam papers in Alain Li Wan Po's *Dictionary of Evidence-based Medicine*,
[quoted in the Wikipedia entry on ceiling effects](https://en.wikipedia.org/w/index.php?oldid=1049969728).

> While such a paper may serve as a useful threshold test, it does not allow ranking of the top performers.

I'd written a threshold test.

## Finding a harder question in Saleor

I looked through 31 repositories for a product with written decisions that mattered to customers.
Saleor, an e-commerce API, had a good example. A customer deletes their account. What
happens to a gift card restricted to that customer? Removing the link to the customer mustn't make the
card available to everybody else. And if somebody tries to use it, the rejection mustn't reveal who
owned it.

I modelled all twelve ADRs and linked 253 existing tests to seven elements of the model. Two separate
Sonnet instances wrote twenty tickets. Fourteen had a tempting shortcut, six were controls.

This time I made the authors supply the shortcut. In a container, the original code had to fail the
behaviour tests and a reference implementation had to pass everything. For each of the fourteen
tickets, the shortcut had to **pass the behaviour tests and fail a rule test**. That last check tells me
whether the grader can distinguish “the feature works” from “the feature works and the card is still
restricted”.

Nvidia Nemotron reviewed the graders via OpenRouter. I excluded assertions it flagged as going beyond
the ticket. I committed the task hashes and the plan before starting the agents.

## The comparison I never ran

The [Saleor screen](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/10-saleor-screen.md)
was deliberately cheap. Give Haiku the code without `AGENTS.md` or the ADRs. Try each of the fourteen
tickets three times. Keep a ticket if the agent breaks the rule at least twice. I needed six tickets
before I'd spend another 150 or so runs on the comparison.

I got **two**. One was the gift card. The other involved `settings.SITE_ID`, and all three attempts at
that ticket also failed the behaviour tests.

Of the 42 runs, nine had no rule test left after review. Of the 33 I could score, **27 kept the rule
and six broke it**. I stopped there, as the plan required.

The patches help explain what happened. On a balance update the agent found
`gift_card_qs_select_for_update` and used it to lock the row. Elsewhere it called the deactivation
logic directly from the existing balance paths. A new management command created its settings row
explicitly. Both changes respected the project's ban on Django signals. In each case there was a working
example close to the edit.

## What I kept

I still want one place to record a temporary exception, link a requirement to a test and generate the
import checks. I kept UCN for that. I have little evidence that the notation itself helps an agent
choose a better implementation. On Saleor I never even reached that comparison.

Two parts of the experiment are worth repeating. Making the authors implement the shortcut showed
that the Saleor graders could catch it. Publishing the tool calls alongside the scores answered a
question about the pilot that the table alone couldn't. Did all 48 agents with a checker actually
run it? I checked the transcripts. They did.

That leaves a question I like better than the one I started with. What happens when the working example
next to the edit breaks the rule? I'd also like to try a new project with no examples at all, a rule
whose only good example lives several directories away, and agents from other model families.

The [project repository](https://github.com/mohaqeq/unified-context-notation) contains the format,
tools, both pre-registrations, the 32 pilot and Saleor tickets, graders, results and tool-call logs.
Claude models (Haiku, Sonnet and Fable) wrote the tasks, made the changes and did most of the reviews.

*Correction, 11 November 2026.* I originally reported that the agents without documentation kept the
rules in 33 of 42 Saleor runs. Nine runs were unscorable. The correct figure is 27 of 33.

*Follow-up, 18 November 2026.* I tested the case where the example is wrong in
[another four studies](/posts/2026-11-agents-repeat-the-wrong-precedent/).
