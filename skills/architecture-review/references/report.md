# The report page

One self-contained HTML file. Everything is inline: the CSS in a `<style>`
block, the diagrams as HTML boxes and inline SVG. No CDN, no web fonts, no
scripts from the network, no diagram library. The page is about code that may
be private, so it carries this in the head and must work with it:

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'none'; style-src 'unsafe-inline'; img-src data:">
```

That policy also blocks scripts, on purpose: the page is static. Text taken
from the repo (file paths, identifiers, commit subjects) is HTML-escaped
before it goes into the page.

## Structure

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="...">
  <title>Architecture review: {{project}}</title>
  <style>/* tokens, layout, diagram classes */</style>
</head>
<body>
  <main>
    <header>…</header>
    <section id="first-pick">…</section>
    <section id="candidates">…</section>
    <section id="looked-at">…</section>
  </main>
</body>
</html>
```

## Header

Project, date, the scope in one line, and how it was chosen ("named by the
user" or "the three most changed areas in the last 6 months"). Then a small
legend for the diagrams: solid box is a module, dashed line is a seam, red
arrow is knowledge leaking across a seam, heavy box is a deep module. No
introduction paragraph.

## First pick

One card at the top: the candidate to do first, one sentence of reason, a
link to its card.

## Candidate card

One `<article>` per candidate, in rank order. The picture carries the card;
the prose is short.

- **Title**: names the change, in the project's domain words: "Put order
  intake behind one interface".
- **Badges**: the strength (Strong, Worth exploring, Speculative) and the
  dependency kind (in process, local stand-in, remote owned, external).
- **Files**: a monospaced list of the files or folders involved, with how
  often they changed in the window when that is the evidence.
- **Before and after**: two diagrams side by side, about 320 pixels tall,
  stacked on a narrow screen.
- **Problem**: one or two sentences. What hurts today, with the number that
  shows it ("14 callers build the same three arguments").
- **Change**: one or two sentences. What would be different.
- **Gains**: up to four bullets of six words or fewer, in the fixed terms:
  "locality: pricing bugs in one module", "tests cross one interface".
- **Evidence**: what was counted or read, and with what ("references via the
  code index", "git log, 6 months").
- **Reopens a decision**: only when it does. One line in a warning-tinted
  box naming the decision and why it is worth reopening.

If a diagram needs a paragraph to be understood, redraw the diagram.

## Diagrams

Choose the form that fits the candidate, and vary them across the page.

- **Boxes and arrows**: modules as bordered `<div>`s in a grid or flex row,
  arrows as an inline SVG laid over the container. The workhorse for "X calls
  Y calls Z". In the after picture the deep module is one heavy box with its
  former parts faded inside it.
- **Cross-section**: horizontal bands stacked top to bottom, one per layer a
  call passes through. Before: six thin bands that each do little. After: one
  thick band with the responsibility named.
- **Mass**: two rectangles per module, interface above implementation,
  heights in proportion. Shallow: the two are nearly the same height. Deep: a
  short interface over a tall implementation.
- **Call tree**: nested boxes for a tree of calls. After: the same tree as
  one box with the now-internal calls faded inside.

**With system-map.** When the `system-map` skill is in this session's skill
list, draw the boxes and arrows form and the call tree form with it instead
of by hand: invoke the skill, follow its "For another skill" section, and
inline the SVG that `map.py svg` writes into the card. One `architecture`
map for before, one for after:

- a module is a node; give it `emphasis: true` when it is the deep module of
  the after picture, and `faded: true` for its former parts kept for
  orientation;
- a seam is a group: the modules on one side of it share a group, and its
  dashed outline is the seam;
- a leak is an edge with `kind: "leak"`, from the module that knows to the
  module whose internals it knows;
- the before map carries `repo` and cites the files the card names, so its
  boxes are checked against the code; the after map is a proposal, so it has
  no `repo` and no citations;
- "N callers" is one node of kind `external` labelled with the count.

The cross-section and mass forms stay hand-drawn: system-map has no shape
for them. Without the skill, draw every form by hand as described here.

Rules for all of them:

- Label every box with the real name from the code, in small uppercase
  monospace so it reads as a schematic.
- Draw only what the candidate is about: at most eight boxes a side. Fold
  the rest into one box labelled "N callers".
- Seams are dashed lines; a leak is a red arrow that crosses one.
- Colour does not carry meaning alone: a leak is also labelled "leak", the
  deep module also has the heavier border.
- Give each SVG a `<title>` that says what it shows.

## Looked at

A short closing list: the areas explored that produced no candidate, and
anything left out of scope. It tells the reader what a clean bill covers.

## Style

Editorial, not a dashboard. Generous whitespace, a readable measure (about 70
characters for prose), one accent colour, red only for leaks and amber only
for warnings. System font stack for text and a monospace stack for names.
Define the colours as custom properties and give them dark values under
`prefers-color-scheme: dark`; diagrams use the same properties so they follow
the theme. No animation.

## Tone

Plain sentences in the fixed vocabulary. No hedging and no preamble. If a
sentence could be a bullet, make it one; if a bullet could go, cut it.
