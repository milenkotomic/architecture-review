# architecture-review

A Claude Code skill that looks for places where the structure of a codebase
makes it hard to understand, change and test, and proposes the few refactors
that would help most. It is read-only: it ends at a choice and a short
write-up, and changes no code.

- **Scoped by change**: it looks where you point, or at the areas that
  changed most in the last six months, because a refactor only pays back
  where the code changes again.
- **At most five candidates**, each checked against the code: the files, the
  caller counts and the history behind every claim.
- **An offline report**: one HTML page with a before and after picture per
  candidate, drawn with inline HTML and SVG. Nothing is loaded from the
  network. With the
  [system-map](https://github.com/milenkotomic/system-map) plugin installed,
  the pictures are laid out by its script and the before picture is checked
  against the code.
- **One fixed vocabulary**: module, interface, depth, seam, adapter,
  leverage, locality, so candidates can be compared.
- **A conversation on the one you pick**: constraints, dependencies, what
  the new module owns, which tests survive, and the steps to get there. On
  request, three subagents design the interface three different ways.
- **It remembers decisions**: what you rejected, and why, is not suggested
  again. Accepted ADRs written with the
  [design-doc](https://github.com/milenkotomic/design-doc) plugin count too,
  and when a refactor needs other people's agreement the review points at
  that plugin for the ADR or the design doc.

Reports and decisions are stored outside the repo, under
`~/.claude/architecture-reviews/<project>/`.

## Install

```
claude plugin marketplace add milenkotomic/claude-plugins
claude plugin install architecture-review@milenkotomic
```

## Use

In Claude Code: "architecture review of the billing module", "where is this
codebase hard to change", "what should we refactor first", or in Spanish
"revisión de arquitectura", "qué refactorizamos primero". Or
`/architecture-review:architecture-review [area or pain point | list]`.

## Layout

- `skills/architecture-review/SKILL.md`: the steps and the rules
- `skills/architecture-review/references/vocabulary.md`: the terms, the
  principles and the dependency kinds
- `skills/architecture-review/references/report.md`: the report page

## Credits

Adapted from the improve-codebase-architecture and codebase-design skills in
[mattpocock/skills](https://github.com/mattpocock/skills) (MIT): the
vocabulary, the deletion test, scoping by hot spots, the before and after
report and "design it twice" come from there. The terms themselves follow
John Ousterhout's "A Philosophy of Software Design" and Michael Feathers's
"seam". This version is read-only, checks each claim against the code, keeps
its report offline and outside the repo, and records decisions between runs.

## License

MIT
