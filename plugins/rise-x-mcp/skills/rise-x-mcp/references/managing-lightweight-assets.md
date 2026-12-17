# Managing Lightweight Assets

A **lightweight asset** is a record you write directly: one call creates it, one call changes it, and there is no draft work item to fill and submit. It suits registers and reference data. The assets in `references/managing-assets.md` are the standard kind, created and edited through the 3-step pattern. The two kinds are stored apart, and neither kind's tools find the other's assets.

Lightweight assets are off by default and turned on per ecosystem.

## Which Kind Is It?

| | Standard asset | Lightweight asset |
|---|---|---|
| **Type is listed by** | `search_flows` (`flowResourceType` = `Entity`), `list_asset_types` | No tool |
| **Type is identified by** | `flowOriginId` (a GUID) | The type's flow **name**, such as `equipment` |
| **Asset id** | Returned by `create_asset` | A GUID you choose before the create |
| **Create / edit** | `create_asset` or `edit_asset`, then `update_work_data_bulk`, then `submit_work` | `create_lightweight_asset`, `update_lightweight_asset`, `import_lightweight_assets` |
| **Read / search** | `get_asset`, `search_assets`, `list_assets` | `get_lightweight_asset`, `search_lightweight_assets` |
| **Delete** | `delete_asset` | `delete_lightweight_asset` |

To decide which tools to use:

1. If the user says "lightweight", or gives a type name that `search_flows` does not return as an asset type, use the lightweight tools.
2. If `search_flows` returns the type, it is a standard type. Use `references/managing-assets.md`.
3. If neither settles it, ask. Never create an asset of the other kind because the first tool failed: the user's app or report reads only one of them.

## Before the First Write

- **Get the type's name from the user.** No tool lists the lightweight types. A display name or an id does not work in its place.
- **Learn the fields.** No tool returns a lightweight type's fields, and `get_asset_type_properties` and `get_flow_data_schema` cover standard types and flows only. Call `search_lightweight_assets(flow_name)` with a small `page_size` and read the `data` of what comes back. An empty field may be missing from a row, so look at several. If the type has no assets yet, ask the user for the fields. A row does not show which fields are required, but a refused create names each one you left out.
- **Choose the id once.** Generate a GUID, keep it, and send the same one if you have to repeat the call. A new GUID on a retry creates a second asset.

A wrong field name cannot slip through here: data that does not fit the type is refused, with a message that names the field. Pitfall #67 in `references/common-pitfalls.md` does not apply.

## Choosing the Write Tool

| You need to… | Use |
|---|---|
| Create one asset | `create_lightweight_asset` |
| Change one field, or add or remove one list item | `update_lightweight_asset` |
| Change several fields of one asset | `import_lightweight_assets` with one item and `conflict="merge"`: one version instead of one per field |
| Create or change many assets | `import_lightweight_assets` |

`conflict="replace"` drops every field the item does not carry. Use it only when you hold the asset's complete data.

## Complete Example: Register Equipment

```
# 1. See what the type's data looks like
search_lightweight_assets(flow_name="equipment", page_size=5)
# items[].data: {"serialNumber": "SN-1", "weight": 12.5}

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

## What the Tools Cannot Do

Tell the user when they ask for one of these, instead of trying a standard tool in its place:

- List, create, or change a lightweight asset **type**. `create_flow` makes a standard type.
- Relate two assets, or share an asset. `get_lightweight_asset` does show an asset's `relationships`.
- Open, commit, or roll back a transaction (a set of changes someone holds back until they commit it).
- Bring back a deleted asset. Confirm a delete with the user first.

## When a Call Is Refused

Follow the envelope's `error.message` and `hint` first. What they don't say:

| Error | Meaning |
|---|---|
| 403 "Access Denied" from `get_asset`, with a hint about drafts | `get_asset` gives this for a lightweight asset's id. Ignore the hint and use `get_lightweight_asset` with the type's name |
| 403, lightweight assets are not turned on | It applies to every lightweight tool in this ecosystem, so stop instead of trying the next one |
| 403, changed by a workflow only | The type does not allow direct changes. Ask the user which workflow changes it |
| 404, asset not found | The id is wrong, **or** the bound user has no access to the asset. Both look the same, so check `whoami` before you say that it doesn't exist |
| 409, already exists with other data | Another asset has this id. If you generated the id, use a new one. Use `conflict="replace"` only when the user wants the existing data gone |
| 409, changed while the request was applied | Someone else saved first. Read the asset again, then repeat your change on the new data |
