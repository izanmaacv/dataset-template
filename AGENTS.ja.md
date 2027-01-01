日本語 | [English](AGENTS.md)

# データ作成エージェント向け

このリポジトリは、relationship-visualizer 用データセットのひな形です。
含まれる「置き換える見本」は架空データです。

## 最初にすること

1. GitHub の「Use this template」で新しいリポジトリを作ります。
2. `meta.json` のID・作品名・時間軸を自分の作品に合わせます。
3. `characters/` と `groups/` の見本を削除・置換します。空のフォルダーもGitに残るよう `.gitkeep` は消しません。
4. README の作品説明・出典・ライセンスへのリンクを更新します。

## ファイル

| 場所 | 役割 |
|---|---|
| `meta.json` | 作品名、時点、関係型、配置設定 |
| `characters/` | 人物。1人1ファイル |
| `groups/` | 国・家・派閥・組織など |
| `dist/dataset.json` | アプリが読む統合データ |
| `tools/dataset.mjs` | 検査・統合CLIの生成済みバンドル |
| `.github/workflows/check.yml` | データのCI検査 |
| `README.md` / `README.en.md` | 人が読む使い方・出典・ライセンス |

## 変更と検査

Node.js 24 を使います。追加インストールは不要です。

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

- 編集先は `meta.json`・`characters/`・`groups/` です。
- build後の `dist/dataset.json` を一緒にコミットします。古いままだとCIが失敗します。
- 公開前に画面で確かめるときは、ツールの左上の作品名→「手元の dataset.json を開く」で `dist/dataset.json` を開きます（ドラッグでも可）。ファイルはブラウザの外に送られません。
- `dist/` と `tools/` は手で編集しません。
- `tools/dataset.mjs` の元ソースは relationship-visualizer の `scripts/dataset.ts` です。
- [dataset-tool のソース](https://github.com/izanmaacv/relationship-visualizer/blob/main/scripts/dataset.ts)を変えたときは、生成済みbundleと `tools/THIRD_PARTY_LICENSES.txt` も同期します。

## 形式の番号

- `meta.json` の `schema_version` は、使う全フィールド・値を含む最小の形式番号にします。
- `category_labels`（形式 `1.1` 以降）で分け方の表示名を変更できます。例: `{"house":{"ja":"寮"}}`。[アプリのデータ仕様](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md#3-metajson)を参照してください。
- 新しいアプリから道具を更新したら `node tools/dataset.mjs version` で番号を確認します。新しい形式の項目・値を使わない限り `schema_version` は上げません。
- アプリの[変更履歴](https://github.com/izanmaacv/relationship-visualizer/blob/main/CHANGELOG.md)と[形式の番号と互換性](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md#9-形式の番号と互換性)を参照します。

## 関係の書き方

関係は1回だけ書きます。`source` は書いた人物、`target` は相手です。
親子のデータ向きと、画面の矢印向きは別です。

| 関係 | 書く側 | 画面の矢印 |
|---|---|---|
| `child_of` | 子 | 親 → 子 |
| `spouse` | どちらか一方 | なし |
| `serves` | 仕える側 | 主君 → 家臣 |
| `succeeds` | 後継者 | 先代 → 後継者 |
| `disciple_of` | 弟子 | 師匠 → 弟子 |
| `loves` | 想う側 | 想う側 → 相手 |
| `sibling`・`engaged`・`lover`・`ally`・`friend`・`hostile`・`same_person` | どちらか一方 | なし |
| `x_` の独自有向関係 | 作品の意味に合わせる | `upper` の側 → 反対側 |

- 関係の書き方はアプリの [DATA_SCHEMA.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md#5-人物同士の関係) を参照します。
- 矢印は常に上の立場から下の立場です。[矢印ルール](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.md#2-相関図)も参照してください。
- 独自の関係IDは `x_` で始め、`custom_relation_types` に定義します。[データ形式](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md#3-metajson)で `upper` を確認します。

## 世代順の系譜

`layout.network.lineage` に世代計算へ使う有向関係IDを並べます。

| 使い方 | 設定 |
|---|---|
| 既定の親子 | 省略、または `["child_of"]` |
| 親子と継承 | `["child_of", "succeeds"]` |
| 一子相伝の師弟 | `["disciple_of"]` |
| 独自の後継関係 | `["child_of", "x_heir"]`。`x_heir` に `upper` を定義 |

- 未定義・無向の関係IDは検証エラーです。
- 弟が兄を継ぐ設定では、後継者が先代より下段になります。
- 詳細はアプリの [系譜ルール](https://github.com/izanmaacv/relationship-visualizer/blob/main/LAYOUT_RULES.md#5-作品ごとの調整) を参照します。

## データの注意

| 項目 | ルール |
|---|---|
| ID | 作品IDは半角小文字・数字・`-`・`_`。人物・グループIDは半角小文字・数字・`_` で、ファイル名と一致させます。ネタバレを含めません。 |
| 登場・公開 | `appear_at` と `reveal_at` を設定し、事実を時点ごとの `states` に分けます。 |
| 説明文 | `summary.ja` は120文字以内、`summary.en` は240文字以内。未来の事実を書きません。 |
| 実在データ | `external_links` に出典を付けます。見つからない事実は作らず、意見が分かれる点はREADMEに記録します。 |
| 不確かな日付 | 概算は `~`、不確かさは `?` を使います。 |
| 権利 | 他作品をもとにするデータの権利確認・許可取得は利用者の責任です。アプリの[利用者の責任](https://github.com/izanmaacv/relationship-visualizer/blob/main/README.md#利用者の責任と免責事項)を確認してください。 |

## PRチェック

- [ ] `node tools/dataset.mjs validate .` が成功する
- [ ] `node tools/dataset.mjs build .` を実行し、`dist/dataset.json` を更新した
- [ ] 出典・時点・ネタバレ・summary長を確認した
- [ ] README の説明、出典、ライセンスを更新した
