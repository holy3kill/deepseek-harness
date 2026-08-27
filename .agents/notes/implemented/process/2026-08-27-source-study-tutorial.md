# Agent Note: Source-study tutorial

Status: implemented

English | [中文](2026-08-27-source-study-tutorial.zh.md)

## Problem

The architecture page is a lookup map and must not carry a teaching sequence. The Cordis tutorial builds a scratch app against the vendored runtime. Neither document is an ordered path that starts from “everything is a plugin,” then names the shipped spine, then follows one call chain in `packages/`. Contributors who want that path have only chat transcripts, which are not durable and are not bilingual pairs.

## Decision

[`docs/source-study/`](../../../../docs/source-study/index.md) is the tutorial that owns that path. The index lists every lesson in three phases (philosophy, runtime skeleton, call-chain traces), sizes each lesson for about ten minutes of reading, and states the three questions a reader should be able to ask of any package. A lesson file exists only when that lesson is written; unpublished titles remain in the index without links so the path stays complete and empty pages do not ship.

Lessons introduce only the idea the step needs and link to owners for behavior: [architecture](../../../../docs/architecture.md), the [Cordis primer](../../../../docs/cordis-primer.md), the [glossary](../../../../docs/glossary.md), package READMEs, and the [capability-seams note](../architecture/2026-06-13-capability-seams.md). They do not become a second architecture map.

The documentation website publishes the series on the develop sidebar, in a group after the Cordis tutorial, because it is the same class of tutorial: an ordered outcome for people learning the harness, not a maintainer workflow or an Agent Note.

[architecture.md](../../../../docs/architecture.md) points at this path as the ordered reading companion. The Cordis tutorial and the first Harness-plugin tutorial link it for readers who already want the shipped source rather than a scratch Cordis app or a first `apply`. This note does not add a row to [docs/AGENTS.md](../../../../docs/AGENTS.md); that file is at its word ceiling, and `docs/cordis-tutorial/` is likewise absent from the taxonomy table.

## Alternatives considered

**Fold the path into architecture.md.** Rejected: the documentation standard forbids a teaching sequence on that page; it is the ordered map, not a lesson series.

**Append chapters to the Cordis tutorial.** Rejected: that tutorial's outcome is a runnable scratch composition against `vendor/cordis/bin.js`. Mixing in a source-reading curriculum would split one tutorial into two outcomes and two setups.

**Keep the curriculum only in an Agent Note.** Rejected: Agent Notes record why a decision beat its alternatives. They are not tutorials and are not the bilingual home for lesson prose.

**A second product-onboarding tutorial.** Rejected under the [one product onboarding path](2026-07-04-doc-tiers-and-budgets.md) rule. This series assumes a checkout and teaches how to read the harness; it does not duplicate README or Web UI first-run steps.

**Stub files for unpublished lessons.** Rejected: empty pages fail as tutorials and create dead site routes. The index lists titles until a lesson file lands with its pair.

**Repository-only docs, unpublished on the site.** Rejected: the Cordis tutorial is already a develop-sidebar series. Hiding the source-study path would leave architecture's pointer resolving only on GitHub while every sibling tutorial is on the site.

## Consequences

Adding a lesson is a documentation change: write the pair, link it from the index table, add a `website/docs.ts` entry, and re-record pairing. The index's unlinked titles are a standing inventory, so a missing file is visible without a separate roadmap document. Readers can treat architecture.md as lookup and this series as order; maintainers must not copy extension-point tables into later lessons.
