---
name: "gdsfactory"
genre: "other"
url: "https://github.com/gdsfactory/gdsfactory"
repo: "gdsfactory/gdsfactory"
license: "Apache-2.0"
stars: 1159
language: "Python"
created: "2020-03-26"
updated: "2026-12-30"
forks: 472
open_issues: 62
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 67231
archived: false
flags: ["unverified"]
risk_notes: "version 10はREADME時点でprerelease。PDK設定と一部コンポーネントAPIが変更されているため、対象PDKとの互換性を確認すること。READMEではPython 3.12以降を要求。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2137814781252043207"]
fetched_at: "2026-12-31T23:09:02.435827+00:00"
---

# gdsfactory

## 出来ること

- Python関数で再利用可能なチップ部品を生成し、ポートを接続して回路を配線し、製造用GDSIIレイアウトを書き出せる。形状、設定、ネットリストを設計コードと併せてテストできる。対象分野としてフォトニクス、アナログ電子回路、量子デバイス、MEMSが挙げられている。

## 目的・背景

- チップ設計をPythonコードで記述し、部品生成から接続・配線・製造用レイアウト出力まで扱うオープンソースライブラリ。READMEはv10をprereleaseとし、Rust coreがKLayoutとkfactoryを置き換える変更、PDK設定と一部APIの変更を説明している。

## 依存関係

- READMEはPythonパッケージの利用にPython 3.12以降を要求。ソースからビルドする場合はRust（rust-toolchain.tomlで指定）とuvが必要。

## 実行条件

- v10 prereleaseを明示的に入れる場合は `python -m pip install "gdsfactory>=10.0.0rc2,<11"`。通常の `pip install gdsfactory` は安定版v9を選ぶ場合がある。WebAssemblyではPyodideの `pyemscripten_2026_0_wasm32` platformを使い、rc3以降のPyodide wheelを利用する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `import gdsfactory as gf`、`@gf.cell` 付き関数内で `gf.Component()` を作り、図形とテキストを配置して返す。その後 `gf.write_gds([hello()], "hello.gds")` でGDSIIを書き出す。

## 変更履歴

- 2027-01-01: 初回登録
