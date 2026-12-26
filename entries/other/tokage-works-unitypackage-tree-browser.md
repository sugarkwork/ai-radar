---
name: "UnityPackage Tree Browser"
genre: "other"
url: "https://github.com/tokage-works/unitypackage-tree-browser"
repo: "tokage-works/unitypackage-tree-browser"
license: "MIT"
stars: 1
language: "Rust"
created: "2026-12-14"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 1059
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、独立した実機検証はしていない。スクリプト検査は決まった書き方を探すもので、安全性を判定せず、DLLの中身も調べない。3Dプレビューはシェーダーを再現しないため、Unity上の見た目と異なる場合がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2133065792761774165"]
fetched_at: "2026-12-26T04:46:37.007478+00:00"
---

# UnityPackage Tree Browser

## 出来ること

- Unityを起動せずに、unitypackageやZIPの中身をツリーと一覧で閲覧し、項目をドラッグまたは展開先フォルダーへ取り出せる。画像・テキスト・Prefabやシーンの構成、FBX・OBJをプレビューできる。C#スクリプト内の指定パターンを検出して該当箇所を表示する機能もある。READMEでは、検査はパターン検索であり安全判定ではないこと、DLLの中身は調べないこと、3Dプレビューはシェーダーを再現しないことを説明している。

## 目的・背景

- Unityを起動せずにunitypackageの内容を確認し、必要なファイルだけを取り出すためのWindows用ツール。

## 依存関係

- ソースからビルドする場合はNode.js（npm）、rust-toolchain.tomlで指定されたRust、Microsoft C++ Build Toolsが必要とREADMEに記載。

## 実行条件

- Windows 11で動作するとREADMEに記載。配布版はSetup版またはPortable ZIP版をReleasesから取得して使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のReleasesからSetup版またはPortable ZIP版を取得する。アプリにunitypackageまたはZIPをドロップするか、「ファイル」→「開く」（Ctrl+O）で選択し、ツリーや一覧で内容を確認する。項目をエクスプローラーへドラッグするか、展開先を指定して選択項目または全項目を展開する。

## 変更履歴

- 2026-12-26: 初回登録
