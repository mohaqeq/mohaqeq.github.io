---
title: "How I work out the architecture of an unfamiliar codebase"
date: 2026-05-24
tags: [software-architecture, tools, ai-agents, static-analysis]
summary: "A directory called domain is a clue. An import of SQLAlchemy inside it is another. My architecture auditor looks for both and shows where it found them."
---

When I see `domain`, `ports` and `adapters` side by side in a checkout, my first guess is that somebody
had hexagonal architecture in mind. Then I open a file under `domain` and find this.

```python
from sqlalchemy import Column
```

Is this the one place somebody took a shortcut, or does every domain object in the project know how
to store itself in a database? The directory tree looks convincing either way.

[Wikipedia](https://en.wikipedia.org/w/index.php?oldid=997844316) calls this *software architecture recovery*
and defines it as “a set of methods for the extraction of architectural information from lower level
representations of a software system, such as source code.”

For [architectural-pattern-auditor](https://github.com/mohaqeq/architectural-pattern-auditor) I started
with two things I can get from a checkout on a laptop. Where do the files live, and which way do the
dependencies run?

## Following an import

The first script inventories the files. A second resolves imports and builds a graph, with an arrow
from each importer to the file it uses. A third groups files into layers. By this point the auditor
can ask whether an adapter imports the domain or the domain imports the adapter.

The pattern checks come next. The hexagonal check looks for the directories above, examines dependencies
between them and searches domain files for references to infrastructure libraries. SQLAlchemy is on that
list, along with Django, Spring, Hibernate and others. A text match can turn up in a comment, which is
one reason I want the line in front of me.

I set two ground rules for the report. It takes two independent structural clues to claim a pattern.
An *Incorrect* verdict should point to a file and line where you can check the claim. If all I have is
a folder layout and I couldn't resolve the imports, the direction of the dependencies is still an open
question.

## Running the scripts

The auditor needs Python 3.9 or later. From its checkout, set `ROOT` to the project you want to examine.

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

The quick pass relies heavily on names and paths. Change both occurrences of `quick` to `deep` for the
per-file checks. The import graph covers 13 language groups, counting TypeScript and JavaScript together.
The others are Python, Java, Kotlin, Scala, Groovy, Go, Rust, C#, Ruby, PHP, Swift and Dart.

## Reading the report

I start at the back of `architecture-audit.md`. The tooling appendix tells me what ran. Missing Jinja2
changes how the report gets printed. Missing NetworkX matters more if I'm investigating a cycle, because
the fallback search stops at depth eight. There's a Python fallback for ripgrep too. The JSON report
records these details for other tools.

The catalogue separates questions about the system as a whole (a modular monolith, say) from questions
about components (repositories, outboxes) and local idioms (factories, strategies). It also describes
trouble spots such as dependency cycles and breaks between layers. The scripts cover a subset of the
catalogue so far.

I packaged the scripts as a Claude Code [skill](https://agentskills.io/specification) so I can ask a
question like “Where does the domain depend on the web layer?” and have Claude walk me through the
findings. I still have to decide what to do about that SQLAlchemy import. Perhaps the team is happy
with it.

If the team wants to keep SQLAlchemy out of the domain, I'd put that rule in import-linter.
In [a later experiment](/posts/2026-11-agents-already-read-the-code/) I tried generating the
import-linter configuration for Python and the dependency-cruiser configuration for TypeScript
from the same notation.
