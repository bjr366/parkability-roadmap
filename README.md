# Parkability™ — Public Roadmap & Issue Tracker

Live NYC curb intelligence powered by PostGIS spatial indexing and real-time NYC DOT sign evaluation.

> **Note:** Core application source code (`bjr366/parkability`) is currently maintained in a private repository during closed alpha. This public companion repository tracks active bugs, spatial/parser edge cases, current release scope, and future milestones transparently.

- **Live Web & API Playground:** https://parkabilitynyc.com
- **Live Issue Tracker:** [Browse Open Bugs & Roadmap](../../issues)

## Triage & Label Taxonomy
| Label | Meaning |
| :--- | :--- |
| `P1: high` | Core accuracy, usability, or visual blocker for beta readiness |
| `P2: low` | Non-blocking polish or minor enhancement |
| `scope: current` | Active v1 / public beta release milestone |
| `scope: future` | Post-launch roadmap & monetization features |
| `area: spatial-engine` | PostGIS segment matching, linear referencing, curb-side geometry |
| `area: parser` | NYC DOT sign text-to-rule regex/NLP evaluation |
| `area: map-ux` | Mapbox/3D buildings, polylines, zoom levels, pan/recenter |
| `area: mobile-ui` | HUD header, authentic DOT sign components, filters, search |
