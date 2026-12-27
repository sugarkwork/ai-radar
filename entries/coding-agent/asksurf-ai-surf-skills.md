---
name: "Surf Skills"
genre: "coding-agent"
url: "https://github.com/asksurf-ai/surf-skills"
repo: "asksurf-ai/surf-skills"
license: "unknown"
stars: 76
language: "unknown"
created: "2026-02-25"
updated: "2026-12-18"
forks: 9
open_issues: 4
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 10
size_kb: 717
archived: false
flags: ["unverified"]
risk_notes: "READMEでは開始時に1日30クレジットを利用できるとありますが、上限の詳細や追加利用の料金・条件はREADMEに記載されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/JarvissRadar/status/2131313242773360699"]
fetched_at: "2026-12-27T19:37:10.782687+00:00"
---

# Surf Skills

## 出来ること

- Surf CLIを通じて、エージェントが暗号資産の市場データ、ウォレット情報、予測市場、オンチェーンデータなどを取得するための手順を提供します。READMEは40以上のブロックチェーンと200以上のデータソースを掲げ、価格、取引所データ、ウォレット、トークン、DeFi、予測市場、オンチェーンSQLなどの照会例を掲載しています。データ範囲はREADMEの説明に基づきます。

## 目的・背景

- 自然言語の依頼から適切なAPI操作を見つけ、パラメータを設定して構造化データを返すよう、エージェントにSurf CLIの使い方を教えるスキルです。

## 依存関係

- Surf CLIが必要です。READMEはCLIの導入先としてSurfの公式ガイドを案内しています。オンチェーンSQLの例ではbashとjqも必要と記載されています。

## 実行条件

- README記載の導入コマンドは `npx skills add asksurf-ai/surf-skills --skill surf` です。skills protocolに対応するエージェントで利用できるとREADMEにあります。開始時はAPIキー不要で1日30クレジットを利用でき、全機能へのアクセスにはSurfへの登録と `surf auth --api-key $API_KEY` が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Surf CLIを公式ガイドに従って導入します。
2. `npx skills add asksurf-ai/surf-skills --skill surf` で `surf` スキルを追加します。
3. 例として `surf market-price --symbol BTC -o json -f body.data` を実行し、市場データをJSONで取得します。

## 変更履歴

- 2026-12-27: 初回登録
