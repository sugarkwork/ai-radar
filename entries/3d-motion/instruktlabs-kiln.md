---
name: "Kiln"
genre: "3d-motion"
url: "https://github.com/instruktlabs/kiln"
repo: "instruktlabs/kiln"
license: "MIT"
stars: 364
language: "JavaScript"
created: "2026-06-23"
updated: "2026-12-01"
forks: 48
open_issues: 7
commits_30d: 97
commit_cadence: "daily"
commits_90d: 100
size_kb: 190987
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120848892690567521"]
fetched_at: "2026-12-07T03:49:18.769152+00:00"
---

# Kiln

## 出来ること

- コーディングエージェントがKilnのジオメトリ・マテリアル用ヘルパーを使ってJavaScriptで3Dアセットを作成・修正する。Kilnはプログラムを実行し、レンダリング表示と構造チェックを返して、GLBを書き出す。編集可能なソースを保持して後から改良できる。READMEは、形状作成、パラメーターによるバリエーション、複数視点レンダリング、測定、画像に依存しない構造QA、ローカルのアセットライブラリ、ソース・GLB・閉じた立体向けSTL/3MFのエクスポートを挙げている。

## 目的・背景

- コーディングエージェントで作成した3Dアセットを、ソースを保ったまま反復修正し、ゲーム等のプロジェクトで利用するためのツール。READMEの作者はKilnで作ったアセットを複数のゲームで使っていると述べている。これは作者の記述であり、独立した実測結果ではない。

## 依存関係

- インストール手順ではNode.js 22または24 LTSとnpmを指定。Kiln自体の開発にはBunが必要と記載されている。

## 実行条件

- ローカルでMCP、CLI、JavaScript/TypeScript SDKを通じて利用でき、READMEは無料・オープンソース・アカウント不要としている。コーディングエージェントがモデルを提供するため、Kilnのツールには別途モデルAPIキーは不要と説明されている。

対応言語: JavaScriptでエージェント作成プログラムを記述し、TypeScript対応SDKも提供するとREADMEに記載。アセット内の自然言語テキスト生成等の対応言語は資料から確認できない。（出典: https://github.com/instruktlabs/kiln）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22または24 LTSとnpmを用意し、空の作業場所で `mkdir kiln-install`、`cd kiln-install`、`npm init -y`、`npm install @instruktlabs/kiln` を実行する。続けて `npx --offline --no -- kiln-init ../my-assets --harness codex` を実行し、`my-assets` に移動してコーディングエージェントを開き、生成された `START.md` の案内に従う。`codex` は例で、READMEは `claude`、`opencode`、`agy`、`hermes`、`copilot`、`cursor-agent` も選択肢として列挙している。エージェントにアセットを依頼し、複数角度で確認・修正して編集可能なソースとGLBを保存する。

## 変更履歴

- 2026-12-07: 初回登録
