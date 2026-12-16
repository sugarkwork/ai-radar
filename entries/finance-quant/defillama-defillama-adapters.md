---
name: "DefiLlama Adapters"
genre: "finance-quant"
url: "https://github.com/DefiLlama/DefiLlama-Adapters"
repo: "DefiLlama/DefiLlama-Adapters"
license: "unknown"
stars: 1283
language: "JavaScript"
created: "2020-11-14"
updated: "2026-12-16"
forks: 8138
open_issues: 32
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 83630
archived: false
flags: ["unverified"]
risk_notes: "The README describes TVL adapter authoring, not wallet monitoring, contract checks, or integration into an AI crypto intelligence terminal. Those capabilities and integration are unverified. The repository API reports the license as unknown. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121728631752028298"]
fetched_at: "2026-12-16T15:26:03.166891+00:00"
---

# DefiLlama Adapters

## 出来ること

- DefiLlama向けのTVLアダプターを作成し、提出できます。READMEは、このリポジトリがTVL用であり、volume、fees、revenue、aggregators、open-interest、active-usersなど他の指標はdimension-adaptersへ提出するよう案内しています。投稿で述べられたAI暗号資産インテリジェンス端末への統合はREADMEでは確認できません。

## 目的・背景

- DefiLlamaへのプロジェクト掲載に使うTVLアダプターを受け付けるリポジトリです。READMEによると、TVLはブロックチェーンデータから計算する必要があります。

## 依存関係

- READMEはNode.jsでのテスト実行と、RPCプロバイダーの変更に使う環境変数を説明しています。必要なNode.js版やその他の依存関係の詳細は、添付READMEからは確認できません。

## 実行条件

- README記載のテスト手順は `node test.js <adapter>` です。履歴時点をUnix timestampまたはYYYY-MM-DDで指定でき、チェーン名を指定して対象チェーンを絞れます。RPCプロバイダーを変更する場合は `.env` に `{CHAIN-NAME}_RPC` 形式の環境変数を設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEから案内されるプロジェクト掲載ガイドを確認し、既存アダプターのパターンに沿ってTVLアダプターを作成します。
2. `node test.js projects/<adapter>/index.js` でテストします。必要に応じてチェーン名や履歴時点を引数に加えます。
3. READMEが案内する質問項目に回答してPRを作成し、「Allow edits by maintainers」を有効にします。

## 変更履歴

- 2026-12-16: 初回登録
