# Managing Lightweight Assets

A **lightweight asset** is a record you write directly: one call creates it, one call changes it, and there is no draft work item to fill and submit. It suits registers and reference data. The assets in `references/managing-assets.md` are the standard kind, created and edited through the 3-step pattern. The two kinds are stored apart, and neither kind's tools find the other's assets.

Lightweight assets are off by default and turned on per ecosystem.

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
| **Delete** | `delete_asset`; the type with `delete_flow` | `delete_lightweight_asset`; the type with `delete_lightweight_asset_type` |

A lightweight type is a flow too, but of a newer kind: `search_flows` and the other flow tools never return or change it.

To decide which tools to use:

1. If the user says "lightweight", or gives a type name that `list_lightweight_asset_types` returns, use the lightweight tools.
2. If `search_flows` returns the type, it is a standard type. Use `references/managing-assets.md`.
3. If neither settles it, ask. Never create an asset of the other kind because the first tool failed: the user's app or report reads only one of them.

## Before the First Write

- **Get the type's name.** `list_lightweight_asset_types` lists the types you can read, each with its `name`. A display name or an id does not work in its place.
- **Learn the fields.** `get_lightweight_asset_type(flow_name)` returns `model.fields`: each field's `path`, `type` and whether it is `required`.
- **Choose the id once.** Generate a GUID, keep it, and send the same one if you have to repeat the call. A new GUID on a retry creates a second asset.

A wrong field name cannot slip through here: data that does not fit the type is refused, with a message that names the field. Pitfall #67 in `references/common-pitfalls.md` does not apply.

## Choosing the Write Tool

| You need to… | Use |
|---|---|
| Create one asset | `create_lightweight_asset` |
| Change one field, or add or remove one list item | `update_lightweight_asset` |
| Change several fields of one asset | `import_lightweight_assets` with one item and `conflict="merge"`: one version instead of one per field |
| Create or change many assets | `import_lightweight_assets` with `conflict="merge"` |

For an asset that exists, `import_lightweight_assets` takes `conflict`: `"merge"`, `"replace"` or `"error"`. The tool description says what each does.

- Pass it every time, even the default `"merge"`, so the call says what it does.
- Use `"replace"` only when you hold the asset's complete data: a field the item does not carry is dropped.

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

Some items of an import can fail while the others are saved (see the tool description). Fix the failed ones before you report success, and send only those again, with the same ids.

## Setting Up a Type

The tool description says who may create a type, which parts of the definition are optional, and what the tool adds or refuses.

```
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

- **The name is permanent.** Its length is limited (see the tool description), and it can't differ from another flow's name only in spaces, hyphens or underscores.
- **Workflow-only assets.** Send the `asset` feature with `editPolicy` `WorkflowOnly` when only a workflow may change the assets.

## Changing a Type

Both tools take the type's current `version` from `get_lightweight_asset_type` and a list of operations, applied all or none:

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
| `publish_lightweight_asset_type` | Keeps the current version in the type's history and publishes the change as the next one |
| `update_lightweight_asset_type` | Changes the current version in place. The old definition is not kept |

Prefer `publish_lightweight_asset_type` for a type that already has assets. What an operation's `id` and `merge` mean is in `update_lightweight_asset_type`'s description.

## Moving a Standard Type

`move_asset_type_to_lightweight` copies a standard asset type and its assets onto a lightweight type, then deletes the standard type if nothing was left behind. What it takes and who may run it are in the tool description.

1. **Check first.** The tool runs check-only unless you pass `check_only=false`, and a check writes nothing. Show the user what the report says:
   - `plan.refusals`: why the type can't move. A type can't move when:
     - more than one of its steps has a form;
     - some of its data is hidden from some readers;
     - a live workflow uses it;
     - a workflow with work still running uses it;
     - a field's path has a space, `$`, `[` or `]`;
     - the new name is taken, or differs from another type's only in spaces, hyphens or underscores.
   - `plan.passwordFields`: fields entered as passwords, which move as plain text.
   - `plan.workflows`, `plan.assetTypes`, `plan.apps`: what uses the standard type. The standard type is kept while another asset type uses it. Apps lose it once it is deleted, and never see the copies.
   - `losesEditing`: who becomes a Viewer. Owners stay Owners; every other user, company or group an asset grants becomes a Viewer.
   - `dataNotMoved`: data left out, by path, such as a value of another type than its field. The standard type is then kept.
2. **Move only when the user agrees.** The real run creates the lightweight type from the standard type's fields, with no field required; the form's layout does not move. Each asset is copied under its own id, with its company, creator, created date and files.
3. **Check that the standard type is gone.** `typeDeleted` says whether it was deleted. It is kept when an asset was not moved, data or files were left behind, another asset type uses it, or other ecosystems share it, and `typeKeptReason` says which. While it is kept:
   - Tell the user that both types now exist and which one their apps read.
   - If assets were not moved, run the move again to finish. That is safe: it uses the type the first run made and copies only the assets it has not copied before, so an asset deleted from the lightweight type stays deleted.
   - If data or files were left behind, another run does not bring them. When the user agrees to lose them, delete the standard type with `delete_flow`.
4. **Read the warnings.** Assets that failed and files that weren't copied come back as warnings, listed in `failed` and `filesNotCopied`.

## Files

A lightweight asset's files are kept on the asset itself, so `list_attachments` never shows them.

- **Upload:** `request_attachment_upload` with `target="lightweight_asset"`, the type's `flow_name` and the asset's id as `target_id`, then `upload_attachment`.
- **Read:** `list_lightweight_asset_attachments`, then `get_lightweight_asset_attachment`, which returns the file in its answer. Its size limit is in the tool description.
- **Remove:** `delete_lightweight_asset_attachment`, which saves a new version of the asset.

## Deleting

Confirm every delete with the user first. `delete_lightweight_asset_type` deletes all the type's assets too, and no later type can take its name.

## What the Tools Cannot Do

Tell the user when they ask for one of these, instead of trying a standard tool in its place:

- Turn lightweight assets on for an ecosystem.
- Share a lightweight asset type, or bring back an earlier version of one.
- Relate two assets, or share an asset. `get_lightweight_asset` does show an asset's `relationships`.
- Open, commit, or roll back a transaction (a set of changes someone holds back until they commit it).
- Bring back a deleted asset or asset type.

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
| 409, another ecosystem uses the collection the name maps to | Nothing was created. Ask the user for another name |
| 409, a type's version is not the one sent | Read the type again with `get_lightweight_asset_type` and check the change still makes sense on the new version before you send it |
