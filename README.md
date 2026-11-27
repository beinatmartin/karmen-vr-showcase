<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Karmen VR — Beyond the screen" src="assets/header-light.svg" width="100%">
</picture>

# Beyond the screen.

Karmen VR is an independently developed virtual reality escape room in progress. Set in a damaged science-fiction facility, the experience explores spatial interaction, puzzle design and environmental storytelling through the gradual restoration of a fictional AI companion.

The project targets Meta Quest 2 and is designed to be playable entirely in Basque. Gameplay currently uses independent local logic; integration with Karmen Core is a future goal.

> This repository is a public engineering case study. The original Unity project remains private.

## 01 — Experience design

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/progression-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/progression-light.svg">
  <img alt="Planned three-battery narrative progression" src="assets/progression-light.svg" width="100%">
</picture>

The planned experience connects three puzzle rewards to the companion's recovery. Each battery represents a narrative milestone rather than a claim of completed functionality.

## 02 — XR architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
  <img alt="Conceptual XR interaction architecture" src="assets/architecture-light.svg" width="100%">
</picture>

Unity provides the development environment. The project configuration includes OpenXR, XR Interaction Toolkit, the Input System and Universal Render Pipeline. The diagram describes the intended separation of input, interaction and local game logic; it is not a verified runtime dependency graph.

## 03 — Puzzle engineering

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/puzzle-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/puzzle-light.svg">
  <img alt="Conceptual four-disc orientation puzzle" src="assets/puzzle-light.svg" width="100%">
</picture>

**Validate the state, not the action count.**

The rotating-disc puzzle is designed around target orientations rather than counting player actions. This makes the solution independent of the order in which the discs are manipulated. The developer has reported progress on the prototype; the current script implementation has not been independently audited.

[State-based puzzle design](case-studies/puzzle-engineering.md) · [Spatial experience design](case-studies/spatial-experience.md)

## 04 — Development status

| Area | Status |
| --- | --- |
| Unity and XR package configuration | Confirmed in repository |
| Rotating-disc puzzle | Prototype progress reported by developer |
| Three-battery progression | Planned experience |
| Basque player-facing content | Design requirement |
| Complete escape room | In development |
| End-to-end Quest 2 validation | Not independently verified |
| Karmen Core integration | Future work |

## 05 — Technology

Unity 6.3 · C# · OpenXR · XR Interaction Toolkit · Input System · Universal Render Pipeline

The package configuration includes Unity Test Framework; successful test execution has not been independently verified.

---

Designed and developed by [Beñat Martín Ulanga](https://github.com/beinatmartin).

*Independent by Design.*
