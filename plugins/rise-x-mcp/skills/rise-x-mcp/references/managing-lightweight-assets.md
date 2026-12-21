# Managing Lightweight Assets

A **lightweight asset** is a record you write directly: one call creates it, one call changes it, and there is no draft work item to fill and submit. It suits registers and reference data. The assets in `references/managing-assets.md` are the standard kind, created and edited through the 3-step pattern. The two kinds are stored apart, and neither kind's tools find the other's assets.

Lightweight assets are off by default and turned on per ecosystem. No tool turns them on.

## Which Kind Is It?

| | Standard asset | Lightweight asset |
|---|---|---|
| **Type is listed by** | `search_flows` (`flowResourceType` = `Entity`), `list_asset_types` | `list_lightweight_asset_types` |
| **Type is identified by** | `flowOriginId` (a GUID) | The type's flow **name**, such as `equipment` |
| **Fields are read with** | `get_asset_type_properties`, `get_flow_data_schema` | `get_lightweight_asset_type` (`model.fields`) |
| **Type is created / changed by** | `create_flow` with `flow_resource_type="Entity"`, the draft tools, `publish_flow` | `create_lightweight_asset_type`, `update_lightweight_asset_type`, `publish_lightweight_asset_type` |
| **Asset id** | Returned by `create_asset` | A GUID you choose before the create |
| **Create / edit** | `create_asset` or `edit_asset`, then `update_work_data_bulk`, then `submit_work` | `create_lightweight_asset`, `update_lightweight_asset`, `import_lightweight_assets` |
| **Read / search** | `get_asset`, `search_assets`, `list_assets` | `get_lightweight_asset`, `search_lightweight_assets` |
| **Delete** | `delete_asset` | `delete_lightweight_asset` |

A lightweight type is a flow too, but of a newer kind, kept apart from the standard flows: `search_flows` and the other flow tools never return or change it, and `list_lightweight_asset_types` never returns a standard type.

To decide which tools to use:

1. If the user says "lightweight", or gives a type name that `list_lightweight_asset_types` returns, use the lightweight tools.
2. If `search_flows` returns the type, it is a standard type. Use `references/managing-assets.md`.
3. If neither settles it, ask. Never create an asset of the other kind because the first tool failed: the user's app or report reads only one of them.

## Before the First Write

- **Get the type's name.** `list_lightweight_asset_types` lists the types you can read, each with its `name`. A display name or an id does not work in its place.
- **Learn the fields.** `get_lightweight_asset_type(flow_name)` returns `model.fields`: each field's `path`, `type` and whether it is `required`. `get_asset_type_properties` and `get_flow_data_schema` cover standard types and flows only.
- **Choose the id once.** Generate a GUID, keep it, and send the same one if you have to repeat the call. A new GUID on a retry creates a second asset.

A wrong field name cannot slip through here: data that does not fit the type is refused, with a message that names the field. Pitfall #67 in `references/common-pitfalls.md` does not apply.

## Choosing the Write Tool

| You need to… | Use |
|---|---|
| Create one asset | `create_lightweight_asset` |
| Change one field, or add or remove one list item | `update_lightweight_asset` |
| Change several fields of one asset | `import_lightweight_assets` with one item and `conflict="merge"`: one version instead of one per field |
| Create or change many assets | `import_lightweight_assets` with `conflict="merge"` |

For an asset that exists, `import_lightweight_assets` takes `conflict`:

| `conflict` | What happens to the existing asset |
|---|---|
| `"merge"` (the default) | The fields the item carries change and the rest stay. An object merges, a list is replaced, and `null` removes the field |
| `"replace"` | The item's data takes the place of all of it, so every field the item does not carry is dropped. Use it only when you hold the asset's complete data |
| `"error"` | The item fails unless its data is the same |

Pass `conflict` every time, even `"merge"`, so the call says what it does.

## Complete Example: Register Equipment

```
# 1. Read the type's fields
get_lightweight_asset_type(flow_name="equipment")
# model.fields: [{path: serialNumber, type: String, required: true}, {path: weight, type: Decimal}]

# 2. Check that the asset does not exist yet: the id is yours, so only a search finds a duplicate
search_lightweight_assets(
    flow_name="equipment",
    filter={"field": "data.serialNumber", "operator": "equals", "values": ["SN-2"]},
)

# 3. Create it
create_lightweight_asset(
    flow_name="equipment",
    asset_id="9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
    data={"serialNumber": "SN-2", "weight": 8},
)
# outcome: Created, version: 1

# 4. Change two fields as one version
import_lightweight_assets(
    items=[{
        "flow": "equipment",
        "id": "9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
        "data": {"serialNumber": "SN-2B", "weight": 9},
    }],
    conflict="merge",
)
# counts: {requested: 1, updated: 1}
```

After an import, read `counts` and `failed` before you report success: `ok` is `true` even when some of the items failed. Fix the failed items and send only those again, with the same ids.

## Setting Up a Type

**The ecosystem needs a short code first.** Each type's assets are stored under a name made from the ecosystem's short code and the type's name, so the code is set once and can never change. Check with the user before you set it, and ask them for the code: 2 to 8 lowercase letters or digits, starting with a letter, such as `acme`. Only an ecosystem orchestrator or owner may set it. Setting the code the ecosystem already has does nothing.

```
set_ecosystem_short_code(short_code="acme")

create_lightweight_asset_type(
    flow_name="equipment",
    definition={
        "settings": [{"name": "displayName", "value": "Equipment"}],
        "model": {"fields": [
            {"path": "serialNumber", "type": "String", "required": True},
            {"path": "weight", "type": "Decimal"},
        ]},
    },
)
# ids.flowId, version: 1
```

- **The name is permanent.** It has at most 64 characters, and it can't differ from another flow's name only in spaces, hyphens or underscores.
- **The tool adds what makes it an asset type.** When the definition has none, it adds the setting `type` `asset` and the `asset` feature with `editPolicy` `Direct`. Send that feature with `editPolicy` `WorkflowOnly` when only a workflow may change the assets.
- **No field may be a `Secret`.** Its values would be stored and returned as plain text, so the create is refused.
- `roles`, `groups` (`{groupId, roles}`) and `relatedFlows` (`{name, flowName, cardinality, roles}`) are optional parts of the definition.

**Changing a type.** Both tools take the type's current `version` from `get_lightweight_asset_type` and a list of operations, applied all or none:

```
publish_lightweight_asset_type(
    flow_name="equipment",
    version=1,
    operations=[
        {"target": "model", "operation": "push", "id": "purchaseDate", "value": {"type": "DateTime"}},
        {"target": "settings", "operation": "set", "id": "displayName", "value": {"value": "Plant equipment"}},
    ],
)
# version: 2
```

| Tool | What it does |
|---|---|
| `publish_lightweight_asset_type` | Keeps the current version in the type's history and publishes the change as the next one. If the change is refused, nothing is published |
| `update_lightweight_asset_type` | Changes the current version in place. The old definition is not kept |

Prefer `publish_lightweight_asset_type` for a type that already has assets. An operation's `id` is the entry it changes: a field's `path`, a role's `id`, a group's `groupId`, or a setting's or feature's `name`. `merge` removes a member you send as `null`.

## Moving a Standard Type

`move_asset_type_to_lightweight` copies a standard asset type and its assets onto a lightweight type. It needs the standard type's `flowOriginId` and a name for the new type. Only an ecosystem orchestrator may run it.

1. **Check first.** The tool runs check-only unless you pass `check_only=false`, and a check writes nothing. Show the user what the report says:
   - `plan.refusals`: why the type can't move. A type with more than one step with a form, with data hidden from some readers, or used by a live workflow or one with work still running can't move.
   - `plan.passwordFields`: fields entered as passwords, which move as plain text.
   - `plan.workflows`, `plan.assetTypes`, `plan.apps`: what uses the standard type. They keep using it and never see the copies.
   - `losesEditing`: who becomes a Viewer. Owners stay Owners; every other user, company or group an asset grants becomes a Viewer.
   - `dataNotMoved`: data left out, by path, such as a value of another type than its field.
2. **Move only when the user agrees.** The real run creates the lightweight type from the standard type's fields, with no field required; the form's layout does not move. Each asset is copied under its own id, with its company, creator, created date and files.
3. **Read the warnings.** Assets that failed and files that weren't copied come back as warnings, listed in `failed` and `filesNotCopied`.

Running it again is safe: it uses the type the first run made and copies only the assets it has not copied before, so an asset deleted from the lightweight type stays deleted. The standard type and its assets stay as they were, so tell the user that both now exist and which one their apps read.

## Files

A lightweight asset's files are kept on the asset itself, so `list_attachments` never shows them.

- **Upload:** `request_attachment_upload` with `target="lightweight_asset"`, the type's `flow_name` and the asset's id as `target_id`, then `upload_attachment`.
- **Read:** `list_lightweight_asset_attachments`, then `get_lightweight_asset_attachment`, which returns the file in its answer. A large file is refused, not cut.
- **Remove:** `delete_lightweight_asset_attachment`, which saves a new version of the asset.

## What the Tools Cannot Do

Tell the user when they ask for one of these, instead of trying a standard tool in its place:

- Turn lightweight assets on for an ecosystem.
- Delete a lightweight asset type, share one, or bring back an earlier version of one. `create_flow` makes a standard type, not a lightweight one.
- Relate two assets, or share an asset. `get_lightweight_asset` does show an asset's `relationships`.
- Open, commit, or roll back a transaction (a set of changes someone holds back until they commit it). `publish_lightweight_asset_type` opens and commits its own.
- Bring back a deleted asset. Confirm a delete with the user first.

## When a Call Is Refused

Follow the envelope's `error.message` and `hint` first. What they don't say:

| Error | Meaning |
|---|---|
| 403 "Access Denied" from `get_asset`, with a hint about drafts | `get_asset` gives this for a lightweight asset's id. Ignore the hint and use `get_lightweight_asset` with the type's name |
| 403, lightweight assets are not turned on | It applies to every lightweight tool in this ecosystem, so stop instead of trying the next one |
| 403, changed by a workflow only | The type does not allow direct changes. Ask the user which workflow changes it |
| 404, asset not found | The id is wrong, **or** the bound user has no access to the asset. Both look the same, so check `whoami` first. If it is the account the user expects, tell them the asset was not found or they have no access to it, and that you can't tell which. Never say that it doesn't exist |
| 409, already exists with other data | Another asset has this id. If you generated the id, use a new one. Use `conflict="replace"` only when the user wants the existing data gone |
| 409, changed while the request was applied | Someone else saved first. Read the asset again, then repeat your change on the new data |
| 409, the ecosystem has no short code | Ask the user for a code before you call `set_ecosystem_short_code`: it can never change |
| 409, a type's version is not the one sent | Read the type again with `get_lightweight_asset_type` and check the change still makes sense on the new version before you send it |
