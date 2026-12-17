# Home-Datacenter Design Standards

## Purpose

This document defines the visual standards used throughout Home-Datacenter.

## General rules

- One diagram should answer one question.
- Keep diagrams simple and uncluttered.
- Use consistent spacing and alignment; prefer clarity over decoration.
- Include the project name, diagram name and baseline date.
- Distinguish observed topology, owner-confirmed information and unverified relationships.

## Shapes

| Component | Shape |
|---|---|
| Internet / external service | Cloud |
| Router / switch / server | Rounded rectangle |
| Logical workload group | Rounded rectangle |

## Connectors and color

- Use straight or orthogonal connectors; avoid crossing lines.
- Solid lines represent documented connections or observed association, not necessarily live reachability.
- Dashed lines represent relationships requiring verification.
- Use restrained slate for external components, blue for network devices and teal for hosts and workload groups. Include text labels so color is not the only signal.
- Use a high-contrast, consistent font and a light diagram canvas for predictable GitHub rendering.

## Naming and storage

- Editable source: `diagrams/drawio/<diagram-name>.drawio`.
- Published image: `diagrams/exports/<diagram-name>.svg`.
- Use lowercase kebab-case filenames and keep source and export in sync.
- Do not embed private addresses, credentials, device identifiers or internal paths.

These standards will evolve as the project grows.
