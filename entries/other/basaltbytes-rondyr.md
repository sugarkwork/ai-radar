---
name: "Rondyr"
genre: "other"
url: "https://github.com/basaltbytes/rondyr"
repo: "basaltbytes/rondyr"
license: "AGPL-3.0"
stars: 2
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-26"
forks: 0
open_issues: 20
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 11274
archived: false
flags: ["unverified"]
risk_notes: "READMEはpre-alphaと明記し、データモデルとHTTP APIはコミット間で変更される可能性があるとしている。分類の精度や運用上の効果は独立検証されていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2126307733473206348"]
fetched_at: "2027-01-02T03:33:10.945386+00:00"
---

# Rondyr

## 出来ること

- Webサイトのフォーム投稿をCloudflareアカウント内に保存し、JevまたはOpenAI Decisionsでスパム、営業勧誘、事業との関連性を分類する。判定が不確かな投稿は自動削除せず「To review」に保留し、人が確認できる。受理した投稿はメール、Webhook、Discord、Slack、Airtableへ転送できる。

## 目的・背景

- Webフォームの投稿を自己管理するCloudflare環境で受け取り、分類と確認を経てチームへ届けるフォームバックエンドとして説明されている。

## 依存関係

- READMEではCloudflare上での実行、分類モデルとしてJev（既定）またはOpenAI Decisionsを説明している。その他の依存関係はREADMEの記載範囲では確認できない。

## 実行条件

- README記載のワンクリックデプロイではCloudflareアカウントとGitHubまたはGitLabアカウントが必要。Workers Freeで試用でき、production向けにはWorkers Paidへのアップグレードを案内している。デプロイ後、セットアップトークンと所有者用パスキーを登録する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、CloudflareのDeployボタンから認証し、既定名を維持して32文字以上のランダムなRONDYR_SETUP_TOKENを設定、Deployを実行する。新しいRondyr URLを開いてトークンを入力し、所有者用パスキーを登録。その後、組織とフォームを作り、生成されたフォームURLをサイトのHTMLフォームのactionに設定する。

## 変更履歴

- 2027-01-02: 初回登録
