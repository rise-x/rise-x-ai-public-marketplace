---
name: rise-x-mcp
description: "You MUST invoke this skill before calling any Rise-X MCP server tool. Use when the user explicitly mentions Rise-X, rise-x, EOP, or a Rise-X ecosystem, or when established conversation context makes the request a Rise-X operation. Covers workflows, layouts/components, dashboards, work items, assets, search/data schemas, actions/approvals, pipelines/exports, integrations/external APIs, app deployment, and AI agent configuration and management. Do not trigger for generic workflow or software requests without Rise-X context, or when only editing the Rise-X MCP server Python implementation."
metadata:
  author: rise-x
---

# Rise-X MCP Server Skill

For background on Rise-X, the EOP platform, value proposition, and target industries, see `references/about-rise-x.md`.

## Domain Model

**Two-tier setup:**
- **Deployment** (dev/test/prod) — fixed at MCP server startup, determines API URL
- **Ecosystem** (workspace name like `MyEcosystem`) — set per-session, determines data scope. An ecosystem is a collection of workflows, work items, assets, and users with access controls for collaboration.

**Entity hierarchy:**
```
Flow (workflow template)
  -> Steps (high-level phases — Kanban columns, e.g. "Order Request", "Fulfilment")
     -> Tasks (discrete units of work assigned to specific parties)
        -> Layout (UI form definition)
           -> Sections (logical groupings of fields)
              -> Components (form fields — text, dates, signatures, etc.)
```

- **Work Item** = running instance of a flow (a live transaction). Created with `create_work(flow_id)`, progresses through steps via `submit_work`. After each task, the platform automatically notifies the party responsible for the next task.
- **Asset Type** (ThingType) = a **template** that defines the structure and fields for a category of entities. Think of it as a *class* or *schema*. Example: a "Vessel" asset type defines fields like IMO number, flag state, tonnage. Under the hood, an asset type is a Flow with `FlowResourceType = Entity`. Created with `create_flow(flow_resource_type="Entity")`, configured with flow/layout/component tools, then published.
- **Asset** (Thing / entity instance) = a **record** created from an asset type. Think of it as an *instance* of the class. Example: "Pacific Explorer" is a Vessel asset with IMO 9876543. Created/edited via the 3-step workflow pattern (`create_asset` → `update_work_data_bulk` → `submit_work`).
- **Lightweight Asset** = a record written directly, with no draft work item to fill and submit. It is a separate kind of asset with its own tools (`create_lightweight_asset`, `search_lightweight_assets`, …), addressed by its type's flow **name** and a GUID you choose. Neither kind's tools find the other's assets. See `references/managing-lightweight-assets.md`.
- **Activities** = workflow automations that run when an action fires (e.g. `StartWork`, `StartCrossEcosystemWork`, `PublishData`, `SendEmail`). They hang off an **action**, configured with `manage_activity` (add/update/delete); discover types + schemas via `get_schema("activities")`. See `references/actions-and-statuses.md` § Activities.

## Multi-Party Workflow Design (Summary)

Rise-X workflows are **multi-party permissioned forms** — each task is a handover between parties. The golden rule: **never create consecutive tasks for the same party** — use sections within one task instead. After each task, the next party is automatically notified.

For the full design guide with examples and asset flow patterns, see `references/building-workflows.md`. To pick a component type, see `references/layouts-and-components.md` § Component Types Reference.

## Pre-Flight Checklist

Before any operation, always:
1. `get_active_ecosystem()` — check if ecosystem is set
2. If null: `list_ecosystems()` then `set_active_ecosystem("name")`
3. Every tool except session tools requires an active ecosystem

## Response Envelopes & Verification (server ≥ Trust & Signal release)

Every mutation tool returns a compact YAML **envelope** instead of echoing the
full entity:

```yaml
ok: true|false
action: <tool name>
entity: flow|layout|component|work|asset|dashboard|integration|…
id: <primary id>                  # e.g. the DRAFT id for create_*_draft
ids: {flowOriginId: …, draftId: …, layoutId: …}   # ids for follow-up calls
…summary fields…                  # added components, steps, status, context
changed: [keys confirmed applied] # PATCH-style tools
counts: {requested: N, persisted: M}
warnings: [{code, path, message}] # ← READ THIS EVERY TIME
hint: <one-liner>
error: {code, message, hint}      # failures (code like http_403, validation)
```

**Rules:**
1. **Always check `warnings[]` after every mutation.** The API silently drops
   unknown properties (200 OK, nothing persisted); the server now diffs your
   request against the saved entity and reports drops as
   `dropped_property` / `dropped_item` / `component_missing`. A warning means
   that part of your request did NOT land — do not report success to the user.
   Codes also include `unverified_writes` and `no_verification`, from
   `update_work_data_bulk`'s read-back (it re-reads the work after writing).
   One exception: a `no_verification` that names a `path` means you wrote
   `null` there, which the read-back cannot confirm; `unverified_writes` then
   fires as well. Neither is a failure — confirm with `get_work(id)`, or clear
   with `""` / `[]` / `{}`, which are verified.
   Work **data** is the one place this rule does not hold uniformly: a write to
   an unmodeled `dataPath` may drop or may persist, depending on the
   deployment. `update_work_data_bulk` re-reads the work and reports `changed` /
   `counts` / `dropped_value`, so you learn what was **stored** without a follow-up
   read — but storage is not correctness: where the path persists, verification
   passes and only `get_flow_data_schema` tells you the path was wrong at all.
   Pitfall #67 has both halves. With `update_work_data` even storage is unknown
   until you call `get_work(id)`, which is what its own hint instructs.
2. `value_differs` warnings are informational (server-side normalisation) —
   **except in `update_work_data_bulk`**, whose verifier treats any diff as
   not-persisted, so such a path is left out of `changed` and lowers
   `counts.persisted`. Its comparison already tolerates the harmless cases
   (`4` vs `4.0`, whitespace, GUID case), so a `value_differs` there is a real
   divergence, not noise. What to DO: **compare the warning's `requested`
   against its `actual`** — cosmetic difference, accept it; semantic difference
   (a date read as a different day, a list back short or reordered), the value
   or its type is wrong, so fix the value. `dropped_value` → the value did not
   land at all and the **path** is what to fix. In no case re-send the same
   value unchanged. See `references/managing-work-items.md`.
3. Need the raw payload? Pass `response_format="full"` — it arrives under
   `result:` with the warnings still attached. This is the mutation envelope
   only: the read tools' `format="full"` (`get_work`, `get_asset`) is a
   different parameter and returns the document directly, with no `result:`
   wrapper and no `warnings[]`.
4. Error envelopes carry a `code` (`http_403`, `validation`, `transient`, …)
   and usually a `hint` with the fix. A **request-side** `validation` error
   (caught before sending) means nothing was sent — fix and retry. An
   **API-side** 4xx can still *partially* persist (the `add_components`
   partial-failure case, in `references/layouts-and-components.md`;
   likewise `update_component`, which can return 400 after committing): when
   a write error is ambiguous, follow the hint and verify the target entity
   (`get_layout` / `get_work`) before assuming nothing changed.
5. Paginated lists (`list_work`, `list_assets`) return
   `{items: […], returned, skip, limit, hasMore, nextSkip}` — pass `nextSkip`
   as `skip` for the next page.

## Flow Sub-Resources — use the dedicated manage_* tools

`update_flow_properties` REJECTS these keys up front (the API used to discard
them silently): `dataPipelines`/`rules` → **`manage_pipeline`**,
`export(s)` → **`manage_export`**, `chains` → **`manage_chain`**,
`cardLayout` → **`manage_card_layout`**, `relatedFlows` →
**`manage_related_flow`**, `columns` → `manage_columns`, `steps`/`actions`/
`userInvites` → step tools. Each manage_* tool follows the same pattern:
`action="list"|"add"|"update"|"delete"` (+ `unset=True` to REMOVE the provided
keys on update) and verifies the saved item in its response.

## Draft/Publish Lifecycle

### Editing a published flow or asset type:
1. `create_flow_draft(original_id)` → envelope `id` is the draft flow ID
2. `get_flow_steps(draft_flow_id)` → get layoutId
3. Check if layout needs drafting:
   - `get_layout(layoutId, format="summary")` → check `publishStatus`
   - If **"Published"** → `create_layout_draft(layoutId, draft_flow_id)` → envelope `id` is the draft layout ID and `sections` carries the section GUIDs. Use the draft ID for all component operations.
   - If **"Draft"** → use the layoutId as-is
4. Edit components on the (draft) layout ID
5. `publish_flow(draft_flow_id)` → publishes flow AND all linked layouts; returns the new published id + `ids.flowOriginId`

### Creating a new flow:
1. `create_flow(...)` → flow + one scaffolded step with its layout, already in draft mode; response carries the steps with layout ids
2. `rename_step(...)` the scaffolded step for the first phase; `add_step(...)` for each further step → response includes `newStep.defaultSectionId` — pass it straight to `add_components` as `parent_section_id` (no `get_layout` round-trip)
3. Edit components directly
4. `publish_flow(flow_id)`

**Do NOT** call `publish_layout` — it does not exist. `publish_flow` handles layout publishing automatically.

**Draft ID Rule:** `create_flow_draft` returns a new draft flow ID, and `create_layout_draft` returns a new draft layout ID. Use these draft IDs for all subsequent edits and publish — the original IDs are read-only and respond with 403 Forbidden.

## Component Type Names

The server validates component types on every write: known-wrong names
(`select`→`input-select`, `rich-text`/`textarea`→`richtext-input`,
`location`→`input-location`, `timesheet`→`timesheet-table`,
`datepicker`→`date-picker`, `text-input`→`input-text`, `checkbox`→`check-box`,
`step-slider`→`step-slider-v1`, `comments`→`comments-box`, …) are **rejected
with the canonical name** before anything is sent, and unknown types produce a
warning. Canonical names you'll use most: `input-text`, `input-select`,
`richtext-input`, `date-picker`, `check-box`, `relatedWork-select` (camelCase W),
`input-location`, `timesheet-table`, `product-toggle-switch`, `data-grid`,
`attachments`, `comments-box`, `search-things`, `section`. Full list:
`get_schema("components")`.

**There is no `input-number`.** A numeric field is `input-text` with
`properties.inputType: "number"` — the server auto-corrects `input-number` (and
`number`) to that for you. Valid `inputType` values: `text` (default),
`number`, `password`, `link` (NOT `email`).

## Routing Table

| User wants to... | Load reference |
|---|---|
| Understand what Rise-X / the EOP is | `references/about-rise-x.md` |
| Set up ecosystem/workspace | `references/session-and-environment.md` |
| View, edit, version, or delete a flow | `references/managing-flows.md` |
| Build a new workflow or asset flow from scratch | `references/building-workflows.md` |
| Create a new asset type or workflow from scratch | `references/managing-asset-types.md` |
| Create, edit, list, or delete asset instances | `references/managing-assets.md` |
| Create, change, search, import, or delete **lightweight** assets or their files; list, set up, change, or delete a lightweight asset type; move a standard asset type onto one; or work out which kind of asset the user means | `references/managing-lightweight-assets.md` |
| Create, get, submit, or update work items | `references/managing-work-items.md` |
| Add/edit/remove UI form fields or layouts | `references/layouts-and-components.md` |
| Configure how a work item / asset renders as a card on a board (`cardConfig` — title, subtitle, status pill, items, icon) | `references/card-layout.md` |
| Configure the side-panel tabs on work items / assets (`flowFeatures.leftPanel` — tabs, `defaultTab`, per-tab label) | `references/managing-flows.md` § Left Panel |
| Add actions (Reject, Send Back), attach activities (StartWork, Start Cross Ecosystem Work), or configure grid columns/statuses | `references/actions-and-statuses.md` |
| Add validation rules to fields or data-grid columns | `references/validation.md` |
| Author or debug expression-valued properties (chart formulas, tooltip values, action conditions, validation rules, computed labels) | `references/dynamicValue.md` |
| Configure timesheet-table components | `references/timesheet-table.md` |
| Configure relationships between work items or assets | `references/relationships.md` |
| Look up schemas or compare across ecosystems | `references/schemas-and-compare.md` |
| Create, edit, or delete performance dashboards (draft and id rules, build order, filters, sections, containers, grid columns) | `references/dashboards.md` |
| Build or fix an aggregated dashboard: a tile has `reportData`, the dashboard has a `dataSource`, or a chart sums inside a sub-array | `references/dashboards-aggregated.md` (after `references/dashboards.md`) |
| Configure a chart or metric card beyond `label` and `width`, or fix a tile that shows blank, `NO DATA`, `0`, `Unknown`, or `undefined` | `references/dashboards-charts.md` (after `references/dashboards.md`) |
| **Find / filter / search / sort works, flows, companies, or assets by ANY condition** (status, date, assignee, `data.*` field value, etc.) — never use `list_*` + client-side filtering | No reference needed for a plain search: the `search_works` / `search_assets` / `search_flows` / `search_companies` descriptions carry the field keys, operators, and projection rules, and `get_flow_data_schema` gives the `data.*` paths |
| Compose a search that takes several calls (paging, counting by a field, date ranges, substring match, several flows at once), or explain a search that returned surprising rows | `references/advanced-search.md` |
| Configure CSV / report exports of work data (incl. expanding data-grid rows into one row each) | `references/exports.md` |
| Configure data pipelines / flow rules (auto data operations on watched-data change — set/copy/map paths, alerts, dates) | `references/pipelines.md` |
| Deploy a federated-app bundle, release a new app version, list/update/delete apps in the registry, or inspect an app's dependencies (the flows, asset types, and agents it uses) (`request_bundle_upload` → PUT zip, or `upload_bundle` where the runtime has it, → `deploy_app`; `list_apps`, `get_app`, `update_app`, `delete_app`) | `references/managing-apps.md` |
| Configure, import, inspect, or test an integration (external API + endpoints called from `JsonEndPoint` activities) | `references/integrations.md`. Load it BEFORE any *mutating* integration call (`update_integration`, `update_integration_endpoint`, `import_integrations`, `delete_integration`, `delete_integration_endpoint`, `test_integration_endpoint`, `test_integration_endpoint_in_flow`): it holds the authoring, secrets, import-repair, and delete protocol. Vendor/auth worked recipes (API key, Bearer, OAuth2 client credentials, webhooks) live in `references/integration-patterns.md`. |
| Create, list, update, or delete AI agent configurations (name, system prompt, model, MCP servers, hosted OpenAI tools) | `references/managing-agents.md` |
| Create, upload files to, check, renew, rename, rebuild, or delete a vector store; wire a corpus into `file_search` or an agent run (vector store, file search, upload documents for an agent, corpus) | `references/managing-vector-stores.md` |
| Upload, list, update, or delete attachments; create or manage routines; create or delete inbound email addresses | No reference file: the tool descriptions carry the rules (`request_attachment_upload`, `upload_attachment`, `list_attachments`; `create_routine`, `update_routine`; `create_email_address`) |
| Look up a tool's exact name, arguments, or per-tool caveats | The tool's own description |
| Diagnose an error, a warning, or an edit that didn't take effect; check the cross-call traps before a first write | `references/common-pitfalls.md` |

## Common Pitfalls

`references/common-pitfalls.md` holds the traps that take more than one tool to
explain (id kinds, drafting a layout that is already a draft, concurrent
work-data writes, guessing `Submit`, works that keep their creation-time flow
version, date field names, writes to an unmodeled path) and a symptom index
that routes an error, a warning, or an empty result to the file that owns the
fix. Read it before the first write of a session, and go there the moment a
call fails or a change doesn't show up in the UI. A trap that one tool's
description states is not repeated there.

**Irreversible:** `replace_section_components` and
`replace_dashboard_section_components` permanently delete every component you
omit, so send the full keep-set; `delete_integration` is a physical delete with
no undo.
