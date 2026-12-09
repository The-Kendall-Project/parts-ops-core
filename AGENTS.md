# AGENTS.md — kendall-control

Read [`docs/constitution/CONSTITUTION.md`](docs/constitution/CONSTITUTION.md) first.

This repo is **`kendall-order-01`** in the org-wide reading order — see
`control-plane`'s `docs/architecture/target-architecture.md` for the full sequence
(this repo comes right after `control-plane` itself, `kendall-order-00`).

## What this repo owns

- **`@kendall/ops-core`** (`package.json`): the shared, config-driven core imported
  by Kendall Ops, Kendall Foundry, and DwellGuide — Agent BoM model + template
  (`src/bomModel.ts`, `src/bomTemplate.ts`), the canonical 14-part Agent schema +
  Tier-1 conformance gate + generator (`src/agentBuilder.ts`), the Skill Context
  Block model (`src/skillBomModel.ts`, `src/skillBomTemplate.ts`), and the
  cross-system registry SDK (`src/registry.ts`).
- **The one cross-system registry**: part-number issuing (`KF-AGT-*`, `KF-SKL-*`,
  `KF-MOD-*`) and the shared `systems` / `agent_registry` / `skills_registry` /
  `modules_registry` tables, backed by `sql/0001_control_plane_registry.sql`
  (applied to the `kendall-control` Supabase project, not to any consumer's own
  database).
- The certification-lifecycle enum enforced on every registry row:
  `draft → in_review → certified → deprecated → retired`.

## What this repo does not own

- Person-level role definitions (Problem Owner, Context Curator, etc.) — those live
  at the org level (Drive AOS-200 / `kendall-ops` System Context page), not here.
- Any consumer product's own local database — `registry.ts`'s whole design point is
  that "product code never queries another product's DB — it calls here"
  (`sql/0001_control_plane_registry.sql` header comment).
- Audit trail / job-runs contracts and flow renderers — both are on the README's
  roadmap but marked "⬜ not yet built."

## Prohibited shortcuts

- **Do not stand up a second registry or certification mechanism elsewhere.** If a
  consumer app (Ops, Foundry, DwellGuide) needs to know whether an agent/skill/module
  is certified, it calls `@kendall/ops-core/registry` (`listRegisteredAgents`, etc.)
  against this repo's Supabase backend — it does not keep its own "is this
  production ready" table or duplicate the `draft/in_review/certified/deprecated/
  retired` status logic locally.
- Do not add a direct table write path (`INSERT`/`UPDATE` grant) to
  `agent_registry` / `skills_registry` / `modules_registry` for `anon`/
  `authenticated` — writes go only through the `SECURITY DEFINER` RPCs
  (`issue_and_register_part`, `record_part_revision`). The legacy
  `register_*` and `issue_part_number` RPCs are service_role only since
  2026-12-09 (KF-STD-PART-0001).
- Do not hold or ship the Supabase `service_role` key in a consumer app. Consumers
  hold the publishable `CONTROL_PLANE_ANON_KEY` plus their own server-only
  `CONTROL_PLANE_SYSTEM_TOKEN`, which can write only their own system's parts.
- Never mint a part number locally or pass one in. Control issues it atomically
  with registration, and it never changes. Version or status changes are new
  revisions via `recordPartRevision`.
