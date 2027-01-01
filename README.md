日本語 | [English](README.en.md)

# dataset-template

**置き換える見本:** 2巻の人物・関係はすべて架空です。自分の作品用に置き換えてください。

## 使い方

1. GitHub の「Use this template」で自分のリポジトリを作ります。
2. `AGENTS.md` を読み、`meta.json`・人物・グループを置き換えます。
3. `node tools/dataset.mjs validate .` で検査します。
4. `node tools/dataset.mjs build .` を実行し、`dist/dataset.json` もコミットします。
5. 公開前に画面で確かめるときは、[相関図ビューアー](https://relationship-visualizer.izanma-acv.workers.dev/)の左上の作品名→「手元の dataset.json を開く」で `dist/dataset.json` を選びます。画面へドラッグしても開けます。
   - ファイルはこのブラウザの中だけに保存し、どこにも送りません。
   - 公開しないデータも、この方法で自分だけで見られます。
6. push 後、次のURLで表示します。

   `https://relationship-visualizer.izanma-acv.workers.dev/?data=<owner>/<repo>`

## 完成例

| 作品 | データ | 画面 |
|---|---|---|
| ヨーロッパの王室 | [dataset-european-royalty](https://github.com/izanmaacv/dataset-european-royalty) | [開く](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-european-royalty) |
| 映画版ハリー・ポッター | [dataset-harry-potter-films](https://github.com/izanmaacv/dataset-harry-potter-films) | [開く](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-harry-potter-films) |
| 本好きの下剋上 | [dataset-ascendance-of-a-bookworm](https://github.com/izanmaacv/dataset-ascendance-of-a-bookworm) | [開く](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-ascendance-of-a-bookworm) |
| スター・ウォーズ | [dataset-star-wars](https://github.com/izanmaacv/dataset-star-wars) | [開く](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-star-wars) |

- ほかのデータセットは、GitHubのトピック [relationship-visualizer-dataset](https://github.com/topics/relationship-visualizer-dataset) で探せます。
- 自分のデータセットにもこのトピックを付けると、一覧に並びます。

## バージョン

| 項目 | 値 |
|---|---|
| データ形式 | `1.0` |
| 対応するツール | `1.0.0` 以降 |
| 確認 | `node tools/dataset.mjs version` |
| 固定リンク | `?data=<owner>/<repo>@<tag>` |

## ファイル

| 場所 | 内容 |
|---|---|
| `meta.json` | 作品名、時間軸、配置設定 |
| `meta.json` の `category_labels` | 分け方の表示名（形式 `1.1` 以降）。例: `{"house":{"ja":"寮"}}`。[アプリのデータ仕様](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md#3-metajson) |
| `characters/` | 人物。1人1ファイル |
| `groups/` | グループ。1つ1ファイル |
| `dist/dataset.json` | 配信用。buildで作る |
| `tools/dataset.mjs` | 検査と統合。手で編集しない |
| `README.md` / `README.en.md` | 日本語・英語の案内 |
| `AGENTS.md` / `AGENTS.ja.md` | 英語のエージェント指示と日本語版 |
| `CLAUDE.md` | `AGENTS.md` を読むための参照 |
| `LICENSE` | 見本データ・説明文のライセンス |

## ライセンス

- この見本データと説明文は [CC0 1.0](LICENSE) です。
- 自分のデータには、自分で適切なライセンスを選んでください。
- `tools/` は CC0 の対象外です。アプリと同じ MIT License です（[全文](tools/THIRD_PARTY_LICENSES.txt)）。
- `tools/dataset.mjs` に含まれるZodも MIT License です（[全文](tools/THIRD_PARTY_LICENSES.txt)）。

## 参考

- [データ形式](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md)
- [配置・系譜ルール](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.md#5-作品ごとの調整)
