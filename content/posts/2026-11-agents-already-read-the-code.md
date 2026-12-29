---
title: "I built a language for coding agents and gave them a test they could already pass"
date: 2026-11-10
tags: [ai-agents, software-architecture, experiments, negative-results]
summary: "Both groups with a checker scored 24 out of 24 in my SQLFluff pilot. I had to change the experiment to find out what the agents could do on their own."
---

In the first draft of my SQLFluff report I marked the hypothesis *supported*. Two reviews later I
changed that word to *inconclusive*.

The figures in the table hadn't changed.

Every time I open a long `AGENTS.md` file I wonder how much of it a coding agent needs for the ticket in
front of it. Would it make fewer mistakes if I gave it a short, precise account of the relevant
decisions?

I spent a few weeks building a little language to find out. By the end I had a useful checker and a
better idea of how to design an experiment that could prove me wrong.

## A notation for the decisions behind the code

Take a rule that forbids the public Python API from importing the command line interface. To check it I
need to know which files belong to each component. Where there's an exception, I also want to record who
approved it and when it runs out. Other rules call for different evidence. An import graph tells me very
little about what a customer sees on a payment history page.

The format is called **Unified Context Notation**, or UCN for short. The sample below sets a few entries
from different examples side by side.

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

I took the component vocabulary from C4 and borrowed ideas from EARS requirements, architecture decision
records (ADRs) and design by contract. Given a task and a token budget, a projector picks the entries
that fit and reports the ones it left out. A validator checks imports, conventions, links to tests and
any exceptions whose expiry date has passed. The exporter writes configurations for import-linter and
dependency-cruiser.

SQLFluff's instructions advised against importing dialect modules directly. When I ran the validator I
found twelve modules doing just that, ten in `rules` and two in `utils`. The project's existing import
contracts all passed. In Excalidraw I found circular dependencies between published packages that hadn't
declared those runtime dependencies.

Running the exported configurations in containers exposed five bugs in my tooling. Once I fixed them my
validator agreed with import-linter and dependency-cruiser. I also replayed 600 SQLFluff commits to see
how much upkeep the UCN model would need. Over that whole period I never had to edit the list of
forbidden dependencies.

I could now count violations. How often would an agent actually break one of these rules?

## An early trial with no violations

I first applied the idea in an
[early trial](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/07-trial-results.md)
with four tasks on the example code from *Architecture Patterns with Python* (`cosmicpython`). One task
asked for an HTTP 400 response for discontinued products. I believed it might lead an agent to put Flask
code in the domain layer.

Each task got one run with no instructions, two with the rules in prose and two with UCN and the
validator. All twenty runs kept the architecture rules. In two of them the agent put a Python `datetime`
into an event that the Redis publisher passed to `json.dumps`. One had UCN and the other had no
instructions at all. I'd written nothing about JSON serialisation.

## Two perfect scores and a problem with the pilot

Before the
[SQLFluff pilot](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/08-pilot.md)
I registered the hypotheses and decision rules. Two Sonnet instances that had never seen UCN wrote
twelve tickets. On nine of them the obvious shortcut would break an import rule. Each ticket came with a
hidden grader that failed on the untouched checkout and passed on a reference solution.

I started a fresh Claude Haiku agent for each run. With one attempt per ticket for the baseline and two
for each group with a checker, that came to 60 runs.

| What Haiku could use | Tasks completed | Violations on shortcut tasks | Median tokens |
|---|---:|---:|---:|
| Code alone | 11/12 | 1/9 | 44,814 |
| `AGENTS.md` and import-linter | 24/24 | 0/18 | 55,213 |
| UCN and its validator | 24/24 | 0/18 | 51,054 |

Under my decision rule UCN had to match the other checked group's success rate, break no more rules and
use fewer tokens. It met all three conditions.

How much room did the test leave for improvement? That was the reviewers' question. Both groups with a
checker had full marks and even the baseline took the shortcut only once. All nine shortcuts involved
rules import-linter could already check.

The token figures also needed a second look. I'd compared about 2 KB of selected context with 65 KB of
instructions. A short paragraph of plain English might have saved just as many tokens.

If all I wanted to know was whether either group could do these tasks, the pilot gave me an answer. To
tell which approach helped more, I needed tasks the agents would sometimes get wrong.

## Saleor and a rule about gift cards

I looked through 31 repositories for a product with written decisions that mattered to customers.
Saleor, an e-commerce API, had a good example. A customer deletes their account. What happens to a gift
card restricted to that customer? Removing the link mustn't make the card available to everybody else.
If somebody later tries to use it, the rejection mustn't reveal who owned it.

I modelled all twelve ADRs and linked 253 existing tests to seven elements of the model. The twenty
tickets were the work of two separate Sonnet instances. The tickets fell into two groups, fourteen with
a tempting shortcut and six controls.

This time I asked the ticket authors to implement the shortcut too. In a container, the original code
had to fail the behaviour tests and a reference implementation had to pass everything. On each of the
fourteen tickets the shortcut had to **pass the behaviour tests and fail a rule test**. Could the grader
tell the difference between deleting an account and deleting it while keeping the gift card restricted?

Nvidia Nemotron reviewed the graders through OpenRouter. I excluded the assertions it flagged as going
beyond the ticket. I committed the task hashes and the plan before starting the agents.

## Why I stopped after 42 runs

Before spending another 150 or so runs on a comparison, I ran a
[screen on Saleor](https://github.com/mohaqeq/unified-context-notation/blob/HEAD/research/docs/10-saleor-screen.md).
Haiku saw the code without `AGENTS.md` or the ADRs. Of the fourteen tickets I needed six on which the
agent broke the rule at least twice in three attempts.

Only **two** qualified. One concerned the gift card. The other involved `settings.SITE_ID`, and all
three attempts at that ticket also failed the behaviour tests.

Nine of the 42 runs dropped out because review had left them with no rule test. Among the 33 runs that
remained scorable, **27 kept the rule and six broke it**. As the plan required, I stopped at that point.

A look at the patches helps to explain what happened. On a balance update, the agent discovered
`gift_card_qs_select_for_update` and locked the row by calling it. Elsewhere it also called the
deactivation logic directly, from balance paths that already existed. A new management command was
written to create its settings row explicitly. Both changes stayed within the project's ban on Django
signals. In each case, there was a working example close to the code under edit.

## What I kept from the work

I kept UCN as a place to record temporary exceptions, link requirements to tests and generate import
checks. I have little evidence that the notation itself helps an agent choose a better implementation.
On Saleor too few tickets qualified to run that comparison.

Two things I'd do again are to make the authors implement the shortcut and to publish the tool calls
alongside the scores. The first showed that the Saleor graders could catch the shortcut. The second let
me check something the pilot table couldn't tell me. Did all 48 agents with a checker actually run it?
According to the transcripts, they did.

One question has stayed with me. What happens when the working example next to the edit breaks the rule?
I'd also like to try a new project with no examples at all, a rule whose only good example lives several
directories away, and agents from other model families.

The [project repository](https://github.com/mohaqeq/unified-context-notation) includes the format, the
tools, both pre-registrations, the 32 pilot and Saleor tickets, the graders, the results and the
tool-call logs. Claude models (Haiku, Sonnet and Fable) wrote the tasks, made the changes and carried
out most of the reviews.

*Correction, 11 November 2026.* The first version of this post said that the agents without
documentation kept the rules in 33 of 42 Saleor runs. Nine runs had no rule test left after review. The
correct figure is 27 of 33.

*Follow-up, 18 November 2026.* I tested what happens when the example is wrong in
[another four studies](/posts/2026-11-agents-repeat-the-wrong-precedent/).
