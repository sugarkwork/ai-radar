---
name: "Crucix"
genre: "other"
url: "https://github.com/calesthio/Crucix"
repo: "calesthio/Crucix"
license: "AGPL-3.0"
stars: 12315
language: "JavaScript"
created: "2026-03-14"
updated: "2026-05-20"
forks: 1856
open_issues: 87
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2721
archived: false
flags: ["unverified"]
risk_notes: "3D地球儀や通知・LLM機能の実用性、データの正確性は独立検証していない。READMEで英語投稿を扱うと記載されているが、機能の日本語対応は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131713424782446959"]
fetched_at: "2026-12-27T09:44:58.832827+00:00"
---

# Crucix

## 出来ること

- READMEによると、27のOSINTデータソースを15分ごとに並列取得し、ダッシュボードに集約する。表示機能として3D WebGL地球儀、火災・航空機・放射線などのマーカー、ニュースや市場データ、データの差分表示が挙げられている。LLMを設定した場合のアイデア生成や、Telegram/Discordへのアラート送信も記載されている。これらはREADME上の機能説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEでは、政府機関や研究機関などに分散した公開情報をローカル環境で集約し、研究者、記者、OSINT分析者などが一つの画面で確認できるようにする目的を説明している。

## 依存関係

- READMEには依存関係はExpress 1件と記載されている。外部データソースや任意のLLM・通知連携に必要な条件は、それぞれの設定に依存する。

## 実行条件

- README記載の要件はNode.js 22以降（native fetch、top-level await、ESMを使用）。Dockerでの起動方法も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneし、ディレクトリへ移動して `npm install` を実行。`.env.example` を `.env` にコピーして必要なAPIキーを設定し、`npm run dev` で起動する。READMEには `npm run dev` が無言で終了する場合の代替として `node --trace-warnings server.mjs` も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
