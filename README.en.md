[日本語](README.md) | English

# dataset-template

**Replace this sample:** All people and relations in the two-volume sample are fictional. Replace them for your own work.

## Getting started

1. Use GitHub’s “Use this template” to create your repository.
2. Read `AGENTS.md`; replace the work ID, title, and timeline in `meta.json`, then replace the sample people and groups.
3. Run `node tools/dataset.mjs validate .`.
4. Run `node tools/dataset.mjs build .` and commit `dist/dataset.json` as well.
5. To check it before publishing, open the [app](https://relationship-visualizer.izanma-acv.workers.dev/), click the work title at the top left, and choose `dist/dataset.json` with “手元の dataset.json を開く” (Open local dataset.json). You can also drag the file into the page.
   - The file is stored only in this browser and is never sent anywhere.
   - Data you do not publish can be viewed privately this way.
6. Push, then open the work with:

   `https://relationship-visualizer.izanma-acv.workers.dev/?data=<owner>/<repo>`

## Examples

| Work | Data | Viewer |
|---|---|---|
| European royalty | [dataset-european-royalty](https://github.com/izanmaacv/dataset-european-royalty) | [Open](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-european-royalty) |
| Harry Potter (films) | [dataset-harry-potter-films](https://github.com/izanmaacv/dataset-harry-potter-films) | [Open](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-harry-potter-films) |
| Ascendance of a Bookworm | [dataset-ascendance-of-a-bookworm](https://github.com/izanmaacv/dataset-ascendance-of-a-bookworm) | [Open](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-ascendance-of-a-bookworm) |
| Star Wars | [dataset-star-wars](https://github.com/izanmaacv/dataset-star-wars) | [Open](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-star-wars) |

- Find more datasets under the GitHub topic [relationship-visualizer-dataset](https://github.com/topics/relationship-visualizer-dataset).
- Add this topic to your own dataset to list it there.

## Version

| Item | Value |
|---|---|
| Data format | `1.0` |
| Compatible app | `1.0.0` and later |
| Check | `node tools/dataset.mjs version` |
| Pinned link | `?data=<owner>/<repo>@<tag>` |

## Files

| Path | Contents |
|---|---|
| `meta.json` | Work title, timeline, and layout |
| `category_labels` in `meta.json` | Grouping labels (format `1.1` or later). Example: `{"house":{"ja":"寮"}}`. [App data schema](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md#3-metajson) |
| `characters/` | One file per person |
| `groups/` | One file per group |
| `dist/dataset.json` | Generated distribution file |
| `tools/dataset.mjs` | Validation and integration CLI; do not edit by hand |
| `README.md` / `README.en.md` | Japanese and English instructions |
| `AGENTS.md` / `AGENTS.ja.md` | English agent guide and Japanese companion |
| `CLAUDE.md` | Reference to `AGENTS.md` |
| `LICENSE` | License for sample data and docs |

## License

- The sample data and documentation are under [CC0 1.0](LICENSE).
- Choose a suitable license for your own data.
- `tools/` is excluded from CC0 and is under the same MIT License as the app ([full text](tools/THIRD_PARTY_LICENSES.txt)).
- Zod bundled in `tools/dataset.mjs` is also under the MIT License; see `tools/THIRD_PARTY_LICENSES.txt`.

## References

- [Data schema](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md)
- [Layout and lineage rules](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.en.md#5-per-work-settings)
