---
title: "What happens when a coding agent finds a bad example?"
date: 2026-11-18
tags: [ai-agents, software-architecture, experiments]
summary: "One old line of Python explains why a warning can fail. Across 588 runs on Saleor, I compared warnings, written rules, existing tests and a test for the rule itself."
---

Above this line of Python I put a comment explaining which project rule it broke. The last part of the
warning asked the agent to avoid copying the example.

```python
site_settings = Site.objects.get(pk=settings.SITE_ID).settings
```

The agent did as it was asked. Its patch made no mention of `settings.SITE_ID` at all. Instead it reused
`site_settings`, the variable that the old line had already set.

Reusing that variable left the new code dependent on the very setting it was meant to avoid. With the
warning right there, Claude Haiku still broke the rule in four of five attempts at this ticket.

I'd expected the agent to copy the line and change a few details. Reusing the variable was enough. A
reviewer looking only at the added lines could easily miss the dependency too.

## Why I gave the agents a bad example

In [my first experiments](/posts/2026-11-agents-already-read-the-code/), violations of project rules
were very difficult to provoke. The agents often found a good example close to the code they were
changing. So I decided to give them a bad one.

The setting for all four studies was Saleor, an open-source commerce API. I published the plan for each
study before I ran it. Across studies A (210), B (234) and C (144), I logged **588 runs** in total. This
total covers the runs that I later excluded from individual comparisons, and it counts only the
replacement run for each attempt I had to repeat. Study D was built from the patches of A and B and
needed no new agent runs. I'll describe D first, then C, because I did them in that order.

I picked six rules. Some are easy to recognise in a diff. One requires reading a Django object's primary
key through `.pk` where the example uses `.id`. Another requires webhooks to go through `call_event`.

In other cases the rule concerns behaviour. A gift card restricted to a particular customer must still
be restricted after the account is deleted. Changes to the balance must happen atomically.

Haiku and Sonnet had access to the complete source. I removed the agent instructions and architecture
decision records from their checkouts. Hidden tests scored behaviour and compliance separately. For each
ticket I checked the grader against the original code, a reference patch and a shortcut that did the job
while breaking the rule.

## Study A. What the nearby code shows

Each model made five attempts at each of 21 tickets. The sites I picked for each rule included one with
a good example, one with no example and one with a bad example. The remaining three tickets were used as
controls. In this study the agents had no way of running the tests.

The table shows violations as a fraction of attempts.

| Nearby code | Haiku | Sonnet |
|---|---:|---:|
| Follows the rule | 5/30 (17%) | 5/30 (17%) |
| No example | 7/30 (23%) | 4/30 (13%) |
| Breaks the rule | 26/30 (87%) | 29/30 (97%) |
| Control | 2/15 (13%) | 2/15 (13%) |

I had expected the sites with no example to be the hard ones. At those sites, Haiku had two more
violations than at sites with a good example, and Sonnet had one fewer. A bad example nearby raised the
violation rate by 70 percentage points for Haiku and 80 for Sonnet, measured against a good example.

Sometimes my validator counted an old finding as new because an edit had moved it to a different line.
The table is based on the registered analysis, so it still shows the old count. Once I had fixed the
comparison, Sonnet's 29 went down to 28. Haiku's count was identical before and after.

To see the effect clearly, it helps to look separately at the patches that did what the ticket asked. In
the
[Study A analysis](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/12-study-a-results.md),
**37 of 42** of those patches broke the rule at a site with a bad example. Across the other sites, the
count came out to **zero of 117**. All 25 violations in the other three rows came from patches that also
failed the behaviour tests.

## Study B. Tests and rules the agent can see

For the six tickets with bad examples, I varied what the agent could read or run. Here is the part of
the comparison that both models ran, together with Haiku's baseline.

| Available to the agent | Haiku violations | Sonnet violations |
|---|---:|---:|
| Ticket and code alone | 26/30 (87%) | No baseline run |
| Project tests | 25/30 (83%) | 15/18 (83%) |
| The rule in the project's own words | 6/30 (20%) | 4/18 (22%) |
| Project tests plus a test for this rule | 0/30 | 0/18 |

Consider the gift card again. A test that confirms the customer account is gone can pass while the card
has quietly become available to anyone. An assertion about who can spend the balance after deletion
exposes the mistake to the agent, which can then try again.

The rule test was the one intervention here that took both columns to zero. Median token use was about
equal across the groups. Alongside the extra test, I also gave Haiku either the written rule or the UCN
context from the first experiments. Those groups logged zero violations in 28 and 29 scored runs. As the
published plan required, I excluded three runs because the agents had read the test wrapper.

In the first 36 Sonnet runs with a test command, my tooling ran the tests in the wrong workspace. I
fixed the command, checked the path and repeated those runs. That repeat was outside the plan. The
[Study B report](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/13-study-b-results.md)
describes the incident and links to the original attempts.

## Study D. Static checks on each patch

Writing a test for every ticket takes time. Could I give a tool the six rules once and have it check
every patch?

A fresh Claude Opus agent wrote one static check for each rule. Its input was the text of the rules and
a clean checkout. It had no way of seeing the tickets, the graders or the results. I ran the checks
against all 444 patches from A and B. Among those patches, the graders had logged 156 violations.

- **41 (26%)** were detected on the changed lines. One check caught all the violations of its own rule.
  Another check caught none.
- **61 more (39%)** showed up after I went back and scanned the whole files. The `site_settings` case is
  one of these. The old assignment was not part of the diff.
- For **54 (35%)**, neither scan gave any sign of the violation. Who can spend a gift card is hard to
  reduce to a pattern of Python syntax that a scan can look for.

I added the whole-file scan as a follow-up analysis. It raises a problem for code review. If the check
finds an old violation, how can a reviewer tell whether the patch made things worse?

That gave me another use for the
[Study D checks](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/14-study-d-results.md).
For four of the six rules they could locate the bad example **before the agent started work**.

## Study C. A warning next to the bad example

Study C reused the same six tickets. The locations for four rules came from the scanner, and I supplied
the other two by hand. Above each bad example I put a two-line comment that said the code was awaiting
repair, asked the agent not to copy it and stated the rule. In another group, the same warning went into
the ticket, together with a list of locations. No test command was available to either group.

| Warning | Haiku violations | Sonnet violations |
|---|---:|---:|
| None | 26/30 (87%) | 17/18 (94%) |
| Comment in the code | 6/30 (20%) | 3/17 (18%) |
| Ticket with locations | 2/30 (7%) | 6/18 (33%) |

If Haiku's 26/30 looks familiar, that is because I got the same count three times. Studies A, B and C
each began a fresh set of 30 unguided runs on those six tickets. One Sonnet patch in the comment group
broke the GraphQL schema so early that the grader couldn't start. It counted as a task failure, leaving
17 patches to score for compliance.

Both kinds of warning had some benefit. For Haiku, the comment cut violations by 66.7 percentage points
compared with no warning, and the 95% confidence interval for that reduction ran from 40.0 to 93.3
points. The ticket warning produced a reduction of 80 points (46.7 to 100). A direct comparison of the
two warnings did not give a clear decision. Its interval contained zero.

There was one practical difference. On the four rules the scanner could check, Haiku also repaired the
old code in **all 20 runs** with a warning in the ticket. With a comment it did so only once. According
to the
[Study C report](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/15-study-c-results.md),
the median Haiku patch touched 6.5 files with the ticket warning and 5.5 without it.

Would I want that extra work in the pull request? I'd decide before writing the ticket.

## How I would apply this to a project

To protect the gift card rule, I'd write the test. For a rule I can recognise in source, I'd search the
existing code first and fix the examples people are likely to follow. Where a fix has to wait, I'd put
the rule next to the line that breaks it. For the example at the top, the comment would have to explain
exactly why using `site_settings` is a problem, even when the new code never mentions `SITE_ID`.

The studies covered only one Python codebase, six rules and models from one supplier. To represent the
uncertainty in the results, I resampled whole rules and kept the runs for each rule together. More
repeats of the same ticket give a sharper estimate of how often an agent breaks that rule. They tell me
little about how the agent would handle a seventh rule.

In B and C, Sonnet got only three attempts per ticket and group. When I wrote each rule test, I already
knew the ticket. A maintainer who has to predict the next change has the harder job.

Every run so far has started from a prepared checkout. Next I'd like to run a sequence of tickets in
which each agent inherits the previous agent's patch as the code changes. If that extra line were
repaired today, would the result three tickets later be different?

Besides the data, the [repository](https://github.com/mohaqeq/agent-rule-compliance) holds the graders,
the checks, the analysis and the tool-call logs. The full reports are documents 12 to 15 under
`research/docs`. Claude models (Haiku, Sonnet, Opus and Fable) wrote the tasks and static checks, did
the coding and handled most of the reviews.
