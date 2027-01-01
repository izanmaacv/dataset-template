English | [日本語](AGENTS.ja.md)

# For dataset authoring agents

This is a starter template for relationship-visualizer datasets. The “replaceable sample” is fictional.

## First steps

1. Use GitHub’s “Use this template” to create a repository.
2. Replace the ID, title, and timeline in `meta.json`.
3. Delete or replace the sample files in `characters/` and `groups/`. Keep `.gitkeep` so an empty folder stays in Git.
4. Update the README with your work description, sources, and license links.

## Files

| Path | Purpose |
|---|---|
| `meta.json` | Work title, timeline, relation types, and layout |
| `characters/` | One file per person |
| `groups/` | Nations, houses, factions, organizations, etc. |
| `dist/dataset.json` | Integrated data read by the app |
| `tools/dataset.mjs` | Generated validation and build CLI bundle |
| `.github/workflows/check.yml` | Dataset CI checks |
| `README.md` / `README.en.md` | Human-readable instructions, sources, and license |

## Edit and validate

Use Node.js 24. No extra install is needed.

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

- Edit `meta.json`, `characters/`, and `groups/`.
- Commit `dist/dataset.json` after each build. CI fails if the committed file is stale.
- To preview before publishing, open `dist/dataset.json` in the app: click the work title at the top left, then “手元の dataset.json を開く” (Open local dataset.json), or drag the file in. The file never leaves the browser.
- Never hand-edit `dist/` or `tools/`.
- The source for `tools/dataset.mjs` is `scripts/dataset.ts` in relationship-visualizer.
- When that [dataset tool source](https://github.com/izanmaacv/relationship-visualizer/blob/main/scripts/dataset.ts) changes, sync the generated bundle and `tools/THIRD_PARTY_LICENSES.txt`.

## Format version

- Keep `meta.json` `schema_version` at the lowest format version that covers every field and value used by the dataset.
- `category_labels` (format `1.1` or later) changes grouping labels; example: `{"house":{"ja":"寮"}}`. See the [app data schema](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md#3-metajson).
- When refreshing tools from a newer app, run `node tools/dataset.mjs version`. Do not raise `schema_version` unless the dataset uses fields or values from a newer format.
- See the app's [CHANGELOG](https://github.com/izanmaacv/relationship-visualizer/blob/main/CHANGELOG.md) and [format-version rules](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md#9-format-version-and-compatibility).

## Authoring relations

Write each relation once. `source` is the authoring person; `target` is the other person.
The data direction and the displayed arrow direction can differ.

| Relation | Who writes it | Displayed arrow |
|---|---|---|
| `child_of` | Child | Parent → child |
| `spouse` | Either one | None |
| `serves` | Vassal | Lord → vassal |
| `succeeds` | Successor | Predecessor → successor |
| `disciple_of` | Disciple | Teacher → disciple |
| `loves` | Person who loves | Person who loves → target |
| `sibling`, `engaged`, `lover`, `ally`, `friend`, `hostile`, `same_person` | Either one | None |
| Custom directed `x_` relation | As defined by the work | `upper` side → the other side |

- See the app's [DATA_SCHEMA.en.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md#5-relations-between-people) for relation fields.
- Arrows always point from the upper role to the lower role. See the app's [arrow rules](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.en.md#arrow-directions).
- Custom relation IDs start with `x_` and are declared in `custom_relation_types`. Set `upper` to `source` or `target` in the [data format](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md#3-metajson).

## Generations and lineage

List the directed relation IDs used for generation rows in `layout.network.lineage`.

| Use | Setting |
|---|---|
| Parent-child only (default) | Omit the field or use `["child_of"]` |
| Parent-child plus succession | `["child_of", "succeeds"]` |
| One-heir teacher-disciple lineage | `["disciple_of"]` |
| Custom succession | `["child_of", "x_heir"]`; define `upper` on `x_heir` |

- Undefined or undirected relation IDs fail validation.
- If a younger brother succeeds an older brother, the successor is placed below the predecessor.
- See the app's [lineage rules](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.en.md#lineage-relations-networklineage).

## Data guidance

| Item | Rule |
|---|---|
| IDs | Work IDs allow lowercase letters, digits, `-`, and `_`. Person/group IDs allow lowercase letters, digits, and `_` and match filenames. Do not include spoilers. |
| Appearance and reveal | Set `appear_at` and `reveal_at`; split facts into time-specific `states`. |
| Summaries | `summary.ja` ≤120 characters; `summary.en` ≤240. Do not include future facts. |
| Real-world data | Cite sources in `external_links`. Do not invent missing facts; record disputed facts in the README. |
| Uncertain dates | Use `~` for approximate dates and `?` for uncertain dates. |
| Rights | Users are responsible for checking rights and obtaining permission for data based on other works. See the app's [user responsibility](https://github.com/izanmaacv/relationship-visualizer/blob/main/README.en.md#user-responsibility-and-disclaimer). |

## Pull request checklist

- [ ] `node tools/dataset.mjs validate .` succeeds.
- [ ] `node tools/dataset.mjs build .` ran and `dist/dataset.json` was updated.
- [ ] Sources, time points, spoilers, and summary lengths were checked.
- [ ] README description, sources, and license were updated.
