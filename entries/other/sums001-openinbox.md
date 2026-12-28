---
name: "OpenInbox"
genre: "other"
url: "https://github.com/sums001/OpenInbox"
repo: "sums001/OpenInbox"
license: "MIT"
stars: 599
language: "TypeScript"
created: "2026-10-23"
updated: "2026-12-24"
forks: 152
open_issues: 10
commits_30d: 28
commit_cadence: "daily"
commits_90d: 77
size_kb: 9961
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版で、バグの可能性と広範なテストの必要性を明記している。実運用前に予備ドメインで試すよう案内されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/zhangsheng5w/status/2137288332140793887"]
fetched_at: "2026-12-28T00:29:38.333141+00:00"
---

# OpenInbox

## 出来ること

- Cloudflare上で独自ドメインのメールを受信し、Resend、Brevo、Mailjet、Cloudflare Email SendingまたはSMTP経由で送信するWebメールアプリ。共有・個人受信箱、エイリアス、検索、ラベル、転送、Webhook、Inbox API、AIエージェント向けMCP endpointなどをREADMEに記載。送信プロバイダーの無料枠やCloudflareのプラン条件が適用される。

## 目的・背景

- 独自ドメインのメールをCloudflareアカウント内で運用し、ユーザー単位の料金やOpenInbox側のメールサーバーを不要にすることを目指す。これはREADMEに記載されたプロジェクトの説明で、費用や無制限運用の独立検証結果ではない。

## 依存関係

- READMEのデプロイ要件はCloudflareアカウント（Cloudflareのネームサーバー上にあるドメイン）、GitHubアカウント。送信にはメール送信プロバイダーのアカウントが必要で、Cloudflare自体から送信する場合はWorkers Paidプランが必要と記載。大きな添付ファイルの保存には任意でR2を使う。

## 実行条件

- Cloudflare WorkersおよびD1を利用する構成。READMEはベータ版とし、重要なメールに依存する前に予備ドメインで試すよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHubアカウントとCloudflareアカウントを用意し、Cloudflareのネームサーバー上にあるドメインを使う。READMEの「Deploy to Cloudflare」からデプロイし、CloudflareのフォームでDeployを実行する。送信機能を使う場合は送信プロバイダーを設定する。

## 変更履歴

- 2026-12-28: 初回登録
