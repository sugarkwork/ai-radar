---
name: "Follow Builders, Not Influencers"
genre: "agent-framework"
url: "https://github.com/zarazhangrui/follow-builders"
repo: "zarazhangrui/follow-builders"
license: "unknown"
stars: 7180
language: "JavaScript"
created: "2026-03-14"
updated: "2026-11-24"
forks: 919
open_issues: 63
commits_30d: 30
commit_cadence: "daily"
commits_90d: 91
size_kb: 6648
archived: false
flags: ["unverified"]
risk_notes: "日本語でのダイジェスト生成に対応するかはREADMEで確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119772492407427531"]
fetched_at: "2026-11-25T00:14:05.465715+00:00"
---

# Follow Builders, Not Influencers

> 出典の確認日時: 2026-11-25 00:13 UTC ～ 2026-11-25 00:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ポッドキャストの新しいエピソード、X上のAIビルダーの投稿、AI企業ブログの記事を要約し、元コンテンツへのリンクを含むダイジェストを作成します。日次または週次で、Telegram、メール、エージェント内など希望する方法で受け取る設定ができます。

## 目的・背景

- インフルエンサーの情報再配信より、製品を作り独自の見解を持つ研究者、創業者、プロダクトマネージャー、エンジニアを追うことを目的に掲げています。情報源のリストは中央で管理され、自動更新されるとREADMEで説明されています。

## 依存関係

- READMEでは、OpenClaw、Claude Code、または同等のAIエージェントとインターネット接続が必要とされています。手動インストール手順ではリポジトリをcloneし、scriptsディレクトリでnpm installを実行します。

## 実行条件

- エージェントが中央フィードをHTTPリクエストで取得し、利用者の設定に沿って要約を作成します。READMEはAPIキー不要と説明しています。Telegramやメール配信を使う場合のキーはローカルの~/.follow-builders/.envに保存すると記載されています。

対応言語: ダイジェストの言語として英語、中国語、または両言語を選択できるとREADMEに記載。（出典: https://github.com/zarazhangrui/follow-builders）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenClawまたはClaude Codeのスキルディレクトリへリポジトリをcloneし、scriptsでnpm installを実行します。その後、エージェントに「set up follow builders」と伝えるか、/follow-buildersを呼び出して、頻度・言語・配信方法を設定します。

## 変更履歴

- 2026-12-05: 初回登録
