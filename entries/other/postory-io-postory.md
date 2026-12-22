---
name: "Postory"
genre: "other"
url: "https://github.com/postory-io/postory"
flags: ["unverified"]
risk_notes: "既存AIサブスクリプションの外部利用は規約違反となる可能性があるとREADMEが警告している。XのAPIは有料。Cloudの料金条件はREADMEでは不明。投稿先によって公開HTTPSや審査・アクセス制限がある。"
repo: "postory-io/postory"
stars: 48
forks: 11
open_issues: 4
size_kb: 73553
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134840351433367777"]
fetched_at: "2026-12-21T07:26:02.519569+00:00"
---

# Postory

## 出来ること

- 投稿、画像、短尺動画を作成し、カレンダーやキューで予約管理できるとREADMEは説明する。X、Instagram、YouTube、LinkedIn、Blueskyなどに対応。MCP、n8n、REST API、Webhookを通じた連携を案内している。

## 目的・背景

- 複数のAIエージェントや手動操作で作成したSNS投稿を同じカレンダーで管理するためのセルフホスト型ツール。

## 依存関係

- ローカル起動にはDocker ComposeとOpenSSLが必要。AI連携にはOpenRouter、Gemini、Ollamaなどを選択できる。SNSへの投稿には各サービスの認証設定が必要で、BlueskyとMastodonはREADME上ではアプリキー不要。

## 実行条件

- READMEの手順はローカル実行向け。OSの明示的な対応範囲は不明。Meta系サービスとTelegramには公開HTTPSアドレスが必要。PinterestはStandardアクセス承認前の投稿公開に制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、git clone https://github.com/postory-io/postory.git → cd postory → ./setup.sh → docker compose up -d の順に実行する。任意のCloudキーはEnterで省略可能。localhost:3000/register を開き、setup.shが表示した一度限りの所有者コードを入力する。遥測を無効化する場合は.envにPOSTORY_TELEMETRY=offを設定する。

## 変更履歴

- 2026-12-22: 初回登録
