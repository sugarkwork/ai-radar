---
name: "AI资源白嫖雷达"
genre: "other"
url: "https://github.com/haiying-ai/ai-freebie-radar"
repo: "haiying-ai/ai-freebie-radar"
license: "MIT"
stars: 12
language: "JavaScript"
created: "2026-11-09"
updated: "2026-12-26"
forks: 0
open_issues: 4
commits_30d: 59
commit_cadence: "daily"
commits_90d: 92
size_kb: 6958
archived: false
flags: ["unverified"]
risk_notes: "無料枠の毎日確認や失効時の自動掲載終了はREADME上の説明で、独立した動作確認はしていない。掲載データの正確性や、各プラットフォームの無料枠の継続・条件は各公式ページで確認が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136376196501741776"]
fetched_at: "2026-12-26T04:07:37.385500+00:00"
---

# AI资源白嫖雷达

## 出来ること

- AIプラットフォームの無料クレジット、GPU計算資源、APIトークン、動画生成枠などを一覧表示するWebアプリ。READMEでは、状態・キーワード・プラットフォーム・資源種類などでの絞り込み、期限や取得方法の表示、日次同期、API、日報・週報、静的サイト出力を説明している。これらはリポジトリ作者の説明で、稼働状況や掲載情報の正確性は独立確認していない。

## 目的・背景

- 各サービスの無料枠情報が複数の公式ページや告知に分散し、期限切れになる問題に対して、無料枠を集約し、期限や取得方法とともに確認できるようにするプロジェクト。

## 依存関係

- READMEによると、本番依存パッケージは2つ。PostgreSQLをデータ層として利用する構成が説明されている。

## 実行条件

- README記載の環境要件はNode.js 18以上。設定はconfig.jsonまたは環境変数で行い、データベース等の接続情報を設定して `node server.js` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneし、プロジェクトディレクトリで `npm install`。`config.example.json`を`config.json`へコピーしてデータベース・クラウドサービス情報を設定し、`PORT=3000 node server.js`で起動する。静的出力は`node scripts/build-edgeone.mjs`を使う。

## 変更履歴

- 2026-12-26: 初回登録
