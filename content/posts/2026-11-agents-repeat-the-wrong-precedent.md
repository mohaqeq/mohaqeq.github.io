---
title: "What happens when a coding agent finds a bad example?"
date: 2026-11-18
tags: [ai-agents, software-architecture, experiments]
summary: "In 588 runs on Saleor, I tried project tests, rule text, warnings and a test for the rule itself. One old line of Python explains why some of them failed."
---

I put a warning above this line of Python telling a coding agent that the line broke a project rule.
I asked it to avoid copying the example.

```python
site_settings = Site.objects.get(pk=settings.SITE_ID).settings
```

The agent obliged. Its patch contained no mention of `settings.SITE_ID`. It used `site_settings`.

The new code still depended on the very setting it was supposed to avoid. In four of five attempts at
this ticket, Claude Haiku broke the rule with the warning sitting right there.

I'd written the warning with a familiar mistake in mind. As
[Wikipedia describes copy-and-paste programming](https://en.wikipedia.org/w/index.php?oldid=1058715114),
“Each instance is copied from above and pasted in again, with minor modifications.” Here the agent
only had to reuse a local variable. A reviewer looking at the added lines could easily miss it too.

## How I got here

In [my first experiments](/posts/2026-11-agents-already-read-the-code/) I had trouble getting agents
to break project rules. They'd often find a good example close to the code they were changing. So I
tried giving them a bad one.

I ran four studies on Saleor, an open-source commerce API. I published the plans before running each
study. I counted **588 runs** across studies A (210), B (234) and C (144). That count includes
the runs I later excluded from individual comparisons and counts only the replacement run for
each attempt I had to repeat. Study D reused the patches from A and B. I'll come to D before C
because that's the order I did them in.

I picked six rules. Some are easy to recognise in a diff. One requires reading a Django object's
primary key through `.pk` where the example uses `.id`. Another requires webhooks to go through `call_event`.
Others concern behaviour. A gift card restricted to a particular customer has to stay restricted after the account
is deleted. Changes to the balance have to be atomic.

Haiku and Sonnet could read the source. I removed the agent instructions and the architecture decision
records from their checkouts. Hidden tests scored the requested behaviour and compliance separately.
For each ticket I checked the grader against the original code, a reference patch and a shortcut that
did the job while breaking the rule.

## Study A. The example next door

Each model had five attempts at each of 21 tickets. For each rule I picked a place with a good example,
one with no example and one with a bad example. The other three tickets were controls. The agents
couldn't run tests in this study.

Each cell shows how often the run broke the rule.

| Nearby code | Haiku | Sonnet |
|---|---:|---:|
| Follows the rule | 5/30 (17%) | 5/30 (17%) |
| No example | 7/30 (23%) | 4/30 (13%) |
| Breaks the rule | 26/30 (87%) | 29/30 (97%) |
| Control | 2/15 (13%) | 2/15 (13%) |

I'd expected trouble where there was no example. Compared with a good example, Haiku had two more
violations and Sonnet had one fewer.
Where there was a bad example, the violation rate rose by 70 percentage points for Haiku and 80 for
Sonnet compared with a good example.

There's a wrinkle in those figures. My validator counted an old finding as new when an edit moved it
to a different line. The table follows the registered analysis. After I fixed the comparison, Sonnet's
29 became 28. Haiku's count stayed the same.

It's worth looking separately at patches that did what the ticket asked. In the
[Study A analysis](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/12-study-a-results.md),
**37 of 42** such patches broke the rule at a site with a bad example. Across the other sites it was
**zero of 117**. All 25 violations in the other three rows came from patches that also failed the
behaviour tests.

## Study B. What a passing test tells the agent

I took the six tickets with bad examples and varied what the agent could read or run. Here's the part
of the comparison both models did, plus Haiku's baseline.

| Available to the agent | Haiku violations | Sonnet violations |
|---|---:|---:|
| Ticket and code alone | 26/30 (87%) | No baseline run |
| Project tests | 25/30 (83%) | 15/18 (83%) |
| The rule in the project's own words | 6/30 (20%) | 4/18 (22%) |
| Project tests plus a test for this rule | 0/30 | 0/18 |

Think of the gift card. A test that confirms the customer account disappeared can pass while the card
has quietly become available to anyone. An assertion about who can spend the balance after deletion
gives the agent a way to see the mistake and try again.

The rule test was the only intervention here that brought both columns to zero. Median token use was
similar across the groups. I also ran Haiku with the extra test plus either the written rule or the
UCN context from the first experiments. Those groups had zero violations in 28 and 29 scored runs.
I excluded three runs under the published plan because the agents read the test wrapper.

In the first 36 Sonnet runs with a test command, my tooling ran the tests in the wrong workspace.
I fixed the command, checked the path and repeated those runs. That repeat was outside the plan.
The [Study B report](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/13-study-b-results.md)
documents the incident and links to the original attempts.

## Study D. Looking at the diff

Writing a test for every ticket is a lot to ask. Could I give a tool the six rules once and have it
check each patch?

A fresh Claude Opus agent wrote one static check per rule. It saw the text of the rules and a clean
checkout. It never saw the tickets, graders or results. I ran the checks against all 444 patches from
A and B. The graders had identified 156 violations.

- **41 (26%)** showed up on the changed lines. One check caught every violation of its rule. Another
  caught none.
- **61 more (39%)** showed up when I went back and scanned the whole files. That's where
  `site_settings` came in. The old assignment was outside the diff.
- **54 (35%)** escaped both scans. It's hard to express who can spend a gift card as a piece of
  Python syntax to look for.

The whole-file scan was a follow-up analysis. It has an obvious drawback for code review. If the check
finds an old violation, how do you tell whether the patch made things worse?

That same drawback suggested a use for the [Study D checks](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/14-study-d-results.md).
For four of the six rules they could locate the bad example **before the agent started work**.

## Study C. Put a warning where the agent will see it

Back to the same six tickets. I used the scanner's locations for four rules and supplied the other
two by hand. I put a two-line comment above each bad example explaining that it was awaiting repair,
asking the agent to avoid copying it and stating the rule. In another group I put the same warning
in the ticket with a list of locations. Neither group had a test command.

| Warning | Haiku violations | Sonnet violations |
|---|---:|---:|
| None | 26/30 (87%) | 17/18 (94%) |
| Comment in the code | 6/30 (20%) | 3/17 (18%) |
| Ticket with locations | 2/30 (7%) | 6/18 (33%) |

If Haiku's 26/30 looks familiar, I got the same count three times. Studies A, B and C each started
a fresh set of 30 runs on those six tickets without guidance. One Sonnet patch in the comment group
broke the GraphQL schema so early that the grader couldn't start. It counted as a task failure,
leaving 17 patches I could score for compliance.

Both warnings helped. For Haiku, the comment reduced violations by 66.7 percentage points compared
with no warning (95% confidence interval for the reduction, 40.0 to 93.3 points). The ticket warning
reduced them by 80 points (46.7 to 100). The direct comparison between the two warnings was less
conclusive. Its interval included zero.

There was a practical difference, though. On the four rules the scanner could check, Haiku repaired
the old code as well in **all 20 runs** with a warning in the ticket. With a comment it did so once.
The [Study C report](https://github.com/mohaqeq/agent-rule-compliance/blob/HEAD/research/docs/15-study-c-results.md)
puts the median Haiku patch at 6.5 files with the ticket warning and 5.5 without a warning.

I'd decide in advance whether I wanted that extra work in the pull request.

## What I'd do on a project

For the gift card I'd write the test. For a rule I could recognise in source, I'd first search the
existing code and fix the examples people are likely to follow. Where a fix has to wait, I'd leave
the rule beside the offending line. In the example at the top I'd say exactly why using
`site_settings` is a problem, even if the new code never mentions `SITE_ID`.

I used one Python codebase, six rules and models from one supplier. To estimate the uncertainty in
the results, I resampled whole rules, keeping the runs for each rule together. Repeating the same
ticket gives me a better idea of how often an agent breaks that rule. It tells me little about how
the agent would handle a seventh rule. Sonnet had only three attempts per ticket and group in B and C.
I also knew the ticket when I wrote each rule test. A maintainer trying to anticipate the next change has a harder job.

All the runs started from a prepared checkout. What I'd like to see next is a sequence of tickets
where each agent inherits the previous agent's patch. Would repairing that extra line today change
what happens three tickets later?

The [repository](https://github.com/mohaqeq/agent-rule-compliance) has the data, graders, checks,
analysis and tool-call logs. The full reports are documents 12 to 15 under `research/docs`. Claude
models (Haiku, Sonnet, Opus and Fable) wrote the tasks and static checks, did the coding and handled
most of the reviews.
