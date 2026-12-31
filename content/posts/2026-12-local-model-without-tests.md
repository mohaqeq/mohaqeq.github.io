---
title: "I stopped giving my local model failing tests, and it still solved the problems"
date: 2026-12-31
tags: [ai-agents, experiments, kotlin, llm]
summary: "Two bugs described only by their symptom, a feature with no tests, and a numerical target that rules out the usual shortcut. A 95B model on my laptop, driven by Claude Code and by Codex, solved all four. Its own tests were weakest where the brief said nothing."
---

Try this in Python:

```bash
python3 -c "print((1e16 + 1) - 1e16)"
```

It prints `0.0`. The 1 is gone, because a double near 1e16 has no room for it. The usual way to sum a sliding window
can lose small values in much the same way: it adds the value that enters and subtracts the value that leaves, and one
large value passing through can wipe out the small ones behind it.

I asked a local model for a sliding sum of non-negative numbers with a relative error of at most 1e-9, in a time that
doesn't grow with the window, and I didn't say that the shortcut was a trap. Codex, running that model on my laptop,
wrote a Python script to try a well-known correction for lost digits. For the values 1e16, 1, 1e-20 and 1e-20 with a
window of 2, the last sum should be 2e-20. The script returned 0, and Codex noted in its reasoning: "Neumaier fails
dramatically." Then it picked another design.

The [first experiment](/posts/2026-12-local-model-coding-ability/) couldn't show this. There the
model had failing tests, empty functions to fill in and a clear target, and it met the target. Whether it can work out
the target for itself stayed open.

## Four tasks without a design hint

The project is the same, [kotlin-llm-from-scratch](https://github.com/mohaqeq/kotlin-llm-from-scratch), and so are
the laptop (an M5 Pro with 48 GiB), the server (Splash 1.9.3) and the model (NemoChonk-Nano-95B-A7B at about 3 bits
per weight). Claude Opus 5.6 acted as the tutor: it prepared the tasks, wrote and tried out the checks for each task
before running it, started the agents and judged the results. The project's existing tests, written rules and code
comments stayed in place, so the agents weren't without any guidance.

Each brief was a short paragraph. This is the complete text for the second bug:

> When I stretch a row of shape [1, 3] to shape [2, 3] with `broadcastTo` and then call `reshape(6)` on the result, I
> get the error "Shape [6] needs 6 values, but data has 3". All tests pass. Find the cause and fix it.

| Task | What the agent was told | What it had to find out |
|---|---|---|
| Bug 1 | Adding a tensor of zeros to another one, both of shape [2, 2, 3], gives a wrong second block | Where the fault is |
| Bug 2 | The error above | That the error message points at the wrong place |
| `concat` | Join tensors along a dimension, and write the tests you need to trust it | Which cases are difficult |
| Sliding sum | The error limit and the speed target | That the usual shortcuts miss the error limit |

Both bugs were put into working code for the experiment. I added the second one after both agents had found the first
within minutes. The existing tests caught it, so the tutor removed the two tests that did, along with a tutorial page
that explains the correct rule. The brief could then truthfully say that all tests pass.

The agents never saw the checks that decided the result. "Solved" means:

- **Bugs:** the cause is fixed, the hidden tests pass, and the agent's new test fails on the broken code.
- **`concat`:** 13 hidden tests pass. The tutor also wrote eight wrong versions of the function, each with one mistake,
  and the agent's own tests have to catch at least six.
- **Sliding sum:** the error limit holds on test data with values from 1e-100 to 1e100, and a window of 500,000 takes at
  most five times as long as a window of 10.

## All four were solved

| Task | Claude Code | Codex |
|---|---|---|
| Bug 1 | solved, 4.3 min | solved, 4.0 min |
| Bug 2 | solved, 3.1 min | solved, 4.3 min |
| `concat` | solved, 6.7 min, catches 7 of 8 wrong versions | solved, 7.0 min, catches 8 of 8 |
| Sliding sum | no code in the first run; solved in the second, 11.9 min | solved, 11.9 min |

Bug 1 was the easy one. Adding zeros should change nothing, but the second block came out as a mixture of rows from the
first and the second. After each block, the code moved back by the wrong distance in one of its two inputs. The correct
line for the other input stood directly above, and Codex spotted it while reading: "Aha obvious bug line 250 ..."

Bug 2 needs a little background. A tensor here is a table whose numbers sit in one flat list, and a stride says how far
to jump in that list for one step along a dimension. The same shape can therefore read the list in different ways:

| Shape [2, 3] | Strides | Stored numbers | What the table shows, row by row |
|---|---|---|---|
| ordinary table | [3, 1] | 1 2 3 4 5 6 | 1 2 3, 4 5 6 |
| stretched row | [0, 1] | 1 2 3 | 1 2 3, 1 2 3 |
| overlapping rows | [1, 1] | 1 2 3 4 5 6 | 1 2 3, 2 3 4 |

`reshape` may reuse the stored numbers only in the first case, and a function called `isContiguous` decides that. The
broken version compared only the last stride. It is 1 in all three rows, so a stretched row passed as an ordinary table,
and `reshape(6)` received three numbers instead of six.

The error message comes from the constructor, so you could be tempted to relax the check there. Or you could treat
stretched tensors as a special case, which makes the reported call work and leaves other tables silently in the wrong
order. Both agents avoided those repairs and compared all the strides. This is Codex's change:

```diff
-            return strides.lastOrNull() == contiguousStrides.lastOrNull()
+            return strides.contentEquals(contiguousStrides)
```

They did have some help. A comment above that line says "Compare the strides with the row-major strides of the shape",
which is what the code should have been doing.

## Three ways to add up a window

The sliding sum is where the two agents parted.

Codex kept the running sum and made it exact. Its solution holds the sum as one very large whole number spread over 35
values of 64 bits, and loses digits only when it writes a result.

Claude Code measured its way through three designs. The first, a tree with one query per window, was accurate in its
own tests but had more work to do for a larger window. Exact decimal numbers came next. It settled on a tree in which
everything outside the current window is zero, so moving the window changes two leaves and nothing is ever subtracted.

The tutor's reference solution cuts the array into blocks as long as the window and adds up each block from both
ends. Any window then needs at most two of those partial sums.

| | Reference | Claude Code | Codex |
|---|---:|---:|---:|
| Window of 10 | 1.7 ms | 47.6 ms | 6.2 ms |
| Window of 500,000 | 2.7 ms | 25.7 ms | 3.5 ms |
| Lines in the source file | 16 | 44 | 134 |

Each time is the median of repeated measurements on a million values, after a warm-up. All three solutions passed the
accuracy and speed checks. The brief didn't ask for simple code, and it shows. Codex considered simplifying its version
"to avoid overengineering" and kept it.

## The case nobody mentioned

The agents' own tests had gaps. For `concat`, one of the wrong versions returns its input unchanged when there is only
one. The values are right, but changing the result later would change the input too. Claude Code's ten tests missed that
version. Codex caught it, with a test that it added after its first tests had passed, when it asked itself what was
missing.

For bug 2, each agent added a single test, and it was the example from the brief. Claude Code even wrote "The same check
can affect other views whose last stride matches" and tested none of them.

So bug 2 ran again with a longer brief, drafted by a fresh agent from the rules I keep for briefing local models. It had
limits, a list of checks and this question: "Where else can the same fault occur? Add a test for at least one such
case." Both agents fixed the bug, and both added a test for a second stretched tensor, with one more dimension. A repair
that treats stretched tensors as a special case still returns the right values in those tests.

The next version of the brief changed only that question: "List the other kinds of input that reach the faulty code. Add
a test for at least one kind that this brief does not mention." Claude Code ran once more. It listed two kinds,
stretched tensors and tensors with custom strides, and tested the overlapping rows from the table above. That test does
catch the special-case repair. It's one run with one agent, but the wording is now in my rules.

The longer brief also said not to add a copy where the code correctly made none. Codex noticed that comparing all the
strides breaks this when a dimension has length 1, because a stride that is never used can't change the order. It
handled that case and tested it. Claude Code compared all the strides in both of its runs, which adds the copy, and
neither report mentions it.

## What went wrong around the model

**A plugin stopped a run.** In the first sliding-sum run, Claude Code loaded a brainstorming skill from a plugin that
I have installed globally. The skill wants a person to approve the design before any code is written. The agent
worked out a design, ended with "Please approve this design", and exited with code 0 and no code. With that one skill
blocked, the second run went through. An unattended run needs a check that something changed, whatever the exit code
says.

**A project check was skipped.** In that second run, Claude Code didn't regenerate the starter code that the course
keeps in the repository. The local build passed, the CI would have rejected the change, and the report didn't mention
it. The report also claimed 35 passing tests, and there were 36. The brief hadn't named the missing step.

**The agent suspected an exam.** Codex shows the model's reasoning, and during `concat` it wrote:

> Interesting git log only Base, perhaps task benchmark repo synthesized. Should implement. Carefully design likely
> hidden tests.

The tutor had flattened the history to a single commit to hide the first bug, so for bug 2 it built one with five
ordinary commits. That didn't settle it. In at least three runs, one of them with the five commits, Codex thought of a
benchmark or hidden tests before it had looked at the history at all. If a model is more careful when it expects to be
graded, these results could be better than those of a normal day. Claude Code's transcripts contain no reasoning text,
so I can't tell whether the same thought came up there.

## What the brief still has to do

In the first experiment, the model settled for the simple version when nothing checked for a better one. With an
accuracy limit and a speed target in the brief, both agents tested their ideas and changed their designs along the way.
I haven't compared a target with a hint on the same problem, so I can't say which of them helps more.

What the brief left open stayed open: the length of the code, the project check nobody named, the kind of input nobody
mentioned. For a bug report, the last one costs two sentences.

These are single runs of small tasks, each needing one changed line or one new function, in a project whose written
rules already ask for tests first. The tutor that judged the work also chose the bugs, and the briefs and transcripts
aren't published. No cloud model did the same tasks. That comparison is still missing.
