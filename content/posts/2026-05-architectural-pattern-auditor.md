---
title: "How I work out the architecture of an unfamiliar codebase"
date: 2026-05-24
tags: [software-architecture, tools, ai-agents, static-analysis]
summary: "My auditor turns folder names and import arrows into architecture findings. It needs two clues for each pattern it claims, and each Incorrect verdict points to a file and line."
---

When `domain`, `ports` and `adapters` sit side by side in a checkout, my first guess is that somebody
planned a hexagonal architecture. Suppose the first file I open under `domain` contains this line.

```python
from sqlalchemy import Column
```

It may mean that somebody took a shortcut in this one place, or that every domain object in the project
knows how to store itself in a database. The directory tree would look the same either way.

Working out the design of a system from its implementation is called *software architecture recovery*. I
wanted to do it with static analysis so I could examine the project without running it.

I started [architectural-pattern-auditor](https://github.com/mohaqeq/architectural-pattern-auditor) with
two things I could find out from a checkout on my laptop. Where does each file live, and which way do
the dependencies run?

## From files to a dependency graph

The first script inventories the files in the checkout. A second script resolves imports into a directed
graph, with an arrow from each importer to the file it uses. A third script then breaks the files down
into layers. From the graph and the layers, the auditor can then ask whether an adapter imports the
domain or the domain imports the adapter.

The hexagonal check looks for the directories named above, examines the dependencies between them and
searches domain files for references to infrastructure libraries. The list includes SQLAlchemy, Django,
Spring and Hibernate. A text match inside a comment is a good example of a misleading hit, and one
reason I want the line in front of me.

I require two independent structural clues before the auditor names a pattern. For an *Incorrect*
verdict I also want a file and line where I can check the claim. If the imports fail to resolve, the
folder layout alone leaves the direction of the dependencies an open question.

## Run the five scripts

The auditor requires Python 3.9 or later. From its checkout, set `ROOT` to the project you want to
examine.

```bash
ROOT=/path/to/your/project
OUT="$ROOT/.architecture-audit"

python3 scripts/scan_repo.py --root "$ROOT" --mode quick --out "$OUT"
python3 scripts/build_import_graph.py --root "$ROOT" --out "$OUT/graph.json"
python3 scripts/detect_layers.py --graph "$OUT/graph.json" --out "$OUT/layers.json"
python3 scripts/detect_patterns.py --root "$ROOT" --mode quick \
  --inventory "$OUT/inventory.json" --graph "$OUT/graph.json" \
  --layers "$OUT/layers.json" --out "$OUT/findings.json"
python3 scripts/render_report.py --findings "$OUT/findings.json" \
  --out "$ROOT/architecture-audit.md" --out-json "$ROOT/architecture-audit.json"
```

The quick pass uses names and paths heavily to infer structure. You only need to change both occurrences
of `quick` to `deep` to get the per-file checks. The import graph covers 13 language groups, where
TypeScript and JavaScript count as one. The twelve other groups are Python, Java, Kotlin, Scala, Groovy,
Go, Rust, C#, Ruby, PHP, Swift and Dart.

## How I read the report

In `architecture-audit.md`, the last section is where I start. The tooling appendix there tells me which
tools actually ran. Running without Jinja2 affects how the report gets printed. If NetworkX is missing,
that matters more for a cycle investigation, because the fallback search stops at depth eight. There's
also a Python fallback for ripgrep. The JSON report records these details for other tools.

The catalogue sorts its questions by scope, from the whole system (a modular monolith, say) down to
components (repositories, outboxes). Local idioms, the third scope, are things like factories and
strategies. It also describes trouble spots, such as dependency cycles and breaks between layers.
However, the scripts cover only a subset of the catalogue so far.

I packaged the scripts as a Claude Code [skill](https://agentskills.io/specification) so that I can ask
a question like “Where does the domain depend on the web layer?” Claude can then walk me through the
findings. The decision about that SQLAlchemy import still rests with me, and perhaps the team is happy
with it.

If the team wants to keep SQLAlchemy out of the domain, I'd write that rule into import-linter. In
[a later experiment](/posts/2026-11-agents-already-read-the-code/) I generated the import-linter
configuration for Python and the dependency-cruiser configuration for TypeScript from the same notation.
