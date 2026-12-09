# Matt Pocock — Super Board

An interactive English-language learning map covering the 27 skills in Matt Pocock's main catalog at **v1.3.2** (research snapshot: December 9, 2026). This is a learning and navigation aid, not a tool that executes agents or skills.

## Open the board

- [Live GitHub Pages site](https://sultanviqor.github.io/super-board/skill-map/#view=ask-matt&node=to-spec)
- [Self-contained HTML file](skill-map/index.html) — no build or CDN dependencies.

Download `skill-map/index.html` and open it in a browser, or run `python -m http.server 8000` from the repository root and visit `http://localhost:8000/skill-map/`.

## Features

- 27 skill nodes, 36 core relationships and 17 views, including project-specific and visual-design maps with their own conditional edges.
- Each skill includes What it is, When to use, How it works, When NOT to use, prerequisites, expected output, a usage example, an expected sequence, related skills and a direct link to the official SKILL.md.
- Search by skill name or situation. Pan, zoom, fit, focus on a node, filter related nodes, and switch between light and dark themes.
- Orthogonal connectors use straight horizontal and vertical segments, dedicated tracks in column and row gutters, and separate ports to reduce clutter.
- Deep links use URL hashes, such as `#view=ask-matt&node=to-spec`.

## Project workflows

- [Fresh Project](https://sultanviqor.github.io/super-board/skill-map/#view=fresh-project&node=setup-matt-pocock-skills): first small feature, large uncertain product, clear multi-session build, or prototype detour.
- [Existing Project](https://sultanviqor.github.io/super-board/skill-map/#view=existing-project&node=ask-matt): small feature, large feature, hard bug, incoming backlog, or architecture improvement.

Each project view includes prerequisites, an example project, selectable workflow paths, clickable skill steps, conditional connectors and guidance on which steps are optional or invoked by other skills. These are teaching routes based on v1.3.2, not new skills or mandatory sequences.

## Visual design / UI-UX

- [Visual Design workflow](https://sultanviqor.github.io/super-board/skill-map/#view=visual-design&node=prototype): fresh UI, existing-page redesign, large redesign, or focused prototype.
- The /prototype detail includes a UI design playbook based on [official UI.md](https://github.com/mattpocock/skills/blob/v1.3.2/skills/engineering/prototype/UI.md), plus an interactive three-variant dashboard example with feedback and selection controls.
- The demonstration is educational, with illustrative data and local in-page decisions. It does not execute an agent or generate a new production design.
- Preserve experimental variants on a throwaway branch, link the source from the implementation issue, and build only the validated design properly for production.

## GitHub Pages

Under **Settings → Pages**, deploy from the **main** branch, **/ (root)**. The site updates when new commits are deployed.

## Scope and sources

- [Source of truth: Matt Pocock skills v1.3.2](https://github.com/mattpocock/skills/tree/v1.3.2) and [AI Hero](https://www.aihero.dev/skills).
- The 27 engineering and productivity skills from the main catalog are included. Miscellaneous and in-progress skills are excluded.
- The coupon/checkout examples and sequences are illustrative teaching scenarios, not verbatim transcripts, actual execution logs, or promises of deterministic output. Some research video transcripts were unavailable.
- Flow and option connectors are conditional guidance. Invocation connectors denote skill dependencies. Not all steps are mandatory, and no EricTechPro-specific ticket count limits are imposed.
- Inspired by [EricTechPro super-board](https://github.com/erictechpro/super-board) (MIT). This is an independent web implementation without that repository's external skills or execution lanes.
- The snapshot is pinned to avoid skill hell. Update only for a genuine need.

## Verification

All 27 nodes, 17 views and deep links were exercised using a simulated DOM. JavaScript syntax, field coverage and edge endpoints were checked. All 202 connector paths across the views were checked for orthogonal segments and card intersections; no intersections were found. Browser visual testing and the live deployment of this revision have not been independently verified.
