# Inline SVG Diagrams

When the **Artifacts** plugin is enabled in a chat, diagrams the assistant draws
as SVG render directly inside the conversation, styled to match the app theme.
Ask for one naturally — "draw a diagram of how JWT authentication works",
"sketch the architecture of X" — and the reply shows a drawing placeholder
while it streams, then the finished diagram inline.

## Theming

Diagrams follow a built-in design system: the assistant draws with named theme
classes instead of hardcoded colors, so the same diagram adapts automatically
to light and dark mode — node fills, strokes, text and arrows all switch with
the app appearance. Colors encode categories (nodes of the same kind share a
color), which keeps multi-part diagrams readable.

Diagrams from older conversations or from models that ignore the design system
(for example, ones that hardcode colors) still render inline; they simply keep
their authored colors and do not adapt to the theme.

## Actions

Hover over a diagram to reveal its actions in the top-right corner:

- **Download** — save as PNG (rendered at 2x, with the current background
  color) or as the original SVG file.
- **Copy as image** — copy a PNG to the clipboard.
- **Open in workspace** — show the same themed diagram in the side panel.
  Inside a subtopic thread the workspace cannot open; switch to the main
  conversation first.

## Scope and safety

Only SVG artifacts render inline. Code, HTML, React and Mermaid artifacts keep
their existing behavior (a card in the conversation that opens the side
workspace). Mermaid code fences in normal replies also render inline as
before.

Every SVG is sanitized before display: scripts, event handlers, `<style>`
blocks, `<use>` and `<foreignObject>` are removed. Stripping `<style>` is
deliberate — inline SVG shares the page with the app, where a style block
would apply to the whole document, not just the diagram. The design system
needs none of these constructs, so well-formed diagrams are unaffected.

Note: the **Artifacts** wiki page describes the generated-image gallery at
`/artifacts`, which is a different feature from chat artifacts and inline
diagrams.
