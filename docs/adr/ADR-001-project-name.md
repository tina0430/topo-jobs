---
status: accepted
date: 2026-07-25
tags: [naming, branding]
---

# ADR-001. Project Name

## Context

This project will be open source, so the name is the first impression.

Naming doesn't stop at the project name either. Modules, classes, and commands all need names. 
A consistent vocabulary means less deliberation each time and code that reads more easily.
So this was treated as choosing a naming world, not picking a single word.

## Criteria

- Short and pronounceable
- Findable in search (a plain dictionary word gets buried)
- Hints at what it does
- Available on GitHub / PyPI / npm
- Has enough vocabulary to keep borrowing from for this project's parts

## The world — climbing

The author's preference, but there are practical reasons too.

Climbing already has the concepts of **route finding, protection, grading, and sharing information**. 
These map directly onto software concepts.

Vocabulary available to this project:

| Term | Climbing meaning | Where it could be used |
|---|---|---|
| Carabiner | Connector | Connectors, ATS adapters |
| Anchor | Fixed protection point | Config, user profile |
| Belay | Holding the rope | Error handling, failure history |
| Cairn | Stack of stones marking a path | Logging, tracing |
| Crag | A cliff with routes on it | Company list, registry |
| Chalk | Preparation before climbing | Preprocessing, text compression |
| Crimp | Gripping a small hold | Compression |
| Bivy | Overnight stop on a wall | Cache |
| Grade | Difficulty rating | Match score |
| Beta | Information on how to climb a route | Match results |
| Crux | The hardest section | Identifying key requirements |
| Scout | Reconnaissance | Collector |

`Carabiner` meaning "connector" needs no explanation. That directness is the
strength of this world.

## Candidates

**Conceptually this project is route finding** — working out where to go on terrain that has no bolts in it. 
The job market is like that. Postings are scattered and nothing marks which ones fit.

`routefinder` was rejected as too long and too much like a GPS app.

| Candidate | Meaning | Assessment |
|---|---|---|
| **Topo** | The route map you read when route finding | Exactly what this tool produces |
| Crux | The hardest section of a route | Good, but closer to "identifying the key part" |
| Beta | Information on how to climb a route | Most accurate meaning, but collides with "beta version" |

## Decision

**`topo-jobs`**

`Topo` was chosen because it matches the tool's stance. **It doesn't decide for you; it draws the map.** 
Whether to climb is the user's call. That is the right posture for an open source tool.

`-jobs` was added for searchability. `topo` alone is already taken on PyPI and npm.

## Availability check (2026-07-25)

| | Status |
|---|---|
| GitHub `topo-jobs` | Available |
| PyPI `topo-jobs` | Available |
| npm `topo-jobs` | Available |
| PyPI `topo` | Taken |
| npm `topo` | Taken |

## Open

Whether the CLI command should be `topo` or `topo-jobs`. 
The package name and the executable name can differ, but a different `topo` on the user's system would collide. → backlog

→ Resolved 2026-07-30: `topo`. No common binary of that name collides in practice. See design.md.

## Outcome

(to be filled in later — how this name actually worked out)
