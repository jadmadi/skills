# SVG Diagram Grammar

Use these rules for EVERY SVG diagram. Do not invent alternatives.

## Diagrams

- **Journey map**: left-to-right swimlanes labeled User / System / Data, showing the primary user flow or execution flow (CLI command, request lifecycle, pipeline).
- **Component tree**: top-down hierarchy, root centered at top, children evenly spaced below parent. For non-UI repos, map modules, packages, or services onto the same tree.
- **Data flow**: small left-to-right or top-down diagram showing data origin → processing step → consumer/UI.
- Keep the same node and edge types for every archetype; label concepts to match the codebase (Screen/Page/Step, Component/Module, External/API/Service).

## Nodes

| Type | Shape | Attributes | Size |
|------|-------|-----------|------|
| **Screen/Page/Step** | `<rect>` | rx=6, fill=var(--node-page), stroke=var(--node-border) | 120×44px |
| **Component/Module** | `<rect>` | rx=4, fill=var(--node-component), stroke=var(--node-border) | 100×36px |
| **External/API/Service** | `<rect>` | rx=16 (pill), fill=var(--node-external), stroke=var(--node-border) | 110×32px |
| **Decision** | `<polygon>` (diamond) | fill=var(--node-decision), stroke=var(--node-border) | — |

Labels:
- font-size=12px, fill=var(--text-primary)
- font-family=var(--font-mono) for component/module labels
- font-family=var(--font-body) for page/step labels
- Center labels in shapes, wrap long labels with `<tspan>` or abbreviate, and keep text inside node bounds

## Edges

| Type | Style | Use For |
|------|-------|---------|
| **Navigation flow** | stroke=var(--edge-flow), stroke-width=1.5, marker-end=url(#arrow-flow) | User navigation, command steps, request stages |
| **Renders/contains** | stroke=var(--edge-contains), stroke-width=1, stroke-dasharray=4 2, marker-end=url(#arrow-contains) | Parent-child components or module containment |
| **Data fetch** | stroke=var(--edge-data), stroke-width=1, stroke-dasharray=2 2, marker-end=url(#arrow-data) | API calls, queries, data loading, output flow |

## Layout Rules

- **Journey map**: left-to-right, swimlanes separated by horizontal bands labeled User / System / Data
- **Component tree**: top-down, root centered at top, children evenly spaced below parent
- **Minimum node spacing**: 24px horizontal, 40px vertical
- Set an explicit `viewBox`, plus `role="img"` and `aria-labelledby="<unique-title-id>"` on each `<svg>`, with a matching `<title id="<unique-title-id>">...</title>` (add a `<desc>` when the diagram is complex). The design contract CSS scales SVGs to `max-width: 100%; height: auto`.
- Give every `id` a diagram-specific prefix so multiple SVGs in one HTML file never duplicate IDs (for example `journey-title`, `journey-arrow-flow`, `tree-arrow-flow`, `flow-arrow-data`).
- **Always include** a `<defs>` block with three colored `<marker>` arrowheads. The sample below uses short IDs; prefix them per diagram when embedding multiple SVGs:

```xml
<defs>
  <marker id="arrow-flow" markerWidth="10" markerHeight="7"
          refX="10" refY="3.5" orient="auto">
    <polygon points="0 0, 10 3.5, 0 7" fill="var(--edge-flow)"/>
  </marker>
  <marker id="arrow-contains" markerWidth="10" markerHeight="7"
          refX="10" refY="3.5" orient="auto">
    <polygon points="0 0, 10 3.5, 0 7" fill="var(--edge-contains)"/>
  </marker>
  <marker id="arrow-data" markerWidth="10" markerHeight="7"
          refX="10" refY="3.5" orient="auto">
    <polygon points="0 0, 10 3.5, 0 7" fill="var(--edge-data)"/>
  </marker>
</defs>
```

## Color Tokens (from design contract)

Use CSS custom properties so the SVG inherits from the page theme:
- `--node-page`: #1e2a45
- `--node-component`: #1e3328
- `--node-external`: #2d2218
- `--node-decision`: #2d1f38
- `--node-border`: #3a4060
- `--edge-flow`: #5b8dee
- `--edge-contains`: #4ecb8d
- `--edge-data`: #e8734a
- `--text-primary`: #e8ecf4 (labels)
