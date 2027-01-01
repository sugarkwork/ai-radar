---
name: "くらし台帳"
genre: "mcp-server"
url: "https://github.com/amasok/kurashi-daicho"
repo: "amasok/kurashi-daicho"
license: "AGPL-3.0"
stars: 0
language: "TypeScript"
created: "2026-12-26"
updated: "2027-01-01"
forks: 0
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12702
archived: false
flags: ["unverified"]
risk_notes: "投稿はMCP利用時のアクセス範囲を設計したと述べていますが、添付READMEでは範囲制御の詳細を確認できません。セルフホストの詳しい手順はREADMEが参照する別文書にありますが、添付資料には含まれていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138977094893961529"]
fetched_at: "2027-01-01T21:41:57.099208+00:00"
---

# くらし台帳

## 出来ること

- 製品・車・契約・免許や旅券・消耗品の期限、書類、お金を記録し、端末間の暗号化と選択した人との共有を行うアプリです。READMEによると、AIエージェントからMCP経由で項目を登録できます。利用できるのは運営者が追加した人に限られます。

## 目的・背景

- 生活に関わる物や契約などの期限・書類・支出をまとめて管理する用途がREADMEに示されています。投稿は、家の情報を必要な範囲だけAIと連携する設計事例として紹介していますが、そのアクセス範囲の仕様は添付READMEから確認できません。

## 依存関係

- README記載の開発・実行手順では、`.node-version` に指定されたNode.js、npm、Cloudflare、GitHubのアカウントが関係します。セルフホストには独自ドメインとR2利用のための支払い方法登録が必要とされています。

## 実行条件

- READMEは `.node-version` のNode.jsを使うよう案内しています。セルフホストでは自分のCloudflareとGitHubアカウントを使います。Cloudflare Email Sendingを選ぶ場合の送信条件はResendと異なり、READMEではベータ機能として説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある開発用の基本手順は `npm ci`、`npm run build`、`npm run dev:worker` です。画面を編集しながら確認する場合は `npm run dev:web` も案内されています。セルフホストの具体的な設定手順はREADMEが参照する `docs/self-host.md` を確認してください。

## 変更履歴

- 2027-01-01: 初回登録
