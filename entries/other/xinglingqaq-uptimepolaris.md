---
name: "Uptime Polaris"
genre: "other"
url: "https://github.com/XingLingQAQ/UptimePolaris"
repo: "XingLingQAQ/UptimePolaris"
license: "MIT"
stars: 185
language: "TypeScript"
created: "2026-11-01"
updated: "2026-12-31"
forks: 63
open_issues: 5
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 13044
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるドメイン・SSL証明書の期限通知は、添付READMEでは確認できない。Telegram・Feishu通知はREADMEに記載があるが、投稿にある各監視対象・設定での動作は独立確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/fhwofjow51260/status/2137912018963505164"]
fetched_at: "2026-12-31T15:35:31.233232+00:00"
---

# Uptime Polaris

## 出来ること

- 公式READMEでは、HTTP・TCP・SSH・RDAP・DNS・WebSocketなどの稼働監視、ホストエージェントによるCPU・メモリ等の報告、OpenAI Chat Completions／Responses・Anthropic Messages・GeminiプロトコルによるAIモデル監視、公開ステータスページ、Telegram・Feishu等への通知を案内している。ゲートウェイやローカルモデルも対象に含むと説明されている。

## 目的・背景

- READMEは、稼働チェック、ホストエージェント、AIモデル監視、公開ステータスページをまとめたセルフホスト型監視システムとして説明している。

## 依存関係

- Cloudflare Workers版はCloudflareのKV binding `CONFIG`、Analytics Engine binding `UPTIME`、Secret `ADMIN_TOKEN`が必須。D1、R2、Queueは任意で、D1がない場合はPostgreSQLを使用するとREADMEに記載。Go版はSQLiteまたはPostgreSQLを利用できる。フロントエンドはReact + TypeScriptとREADMEに記載されている。

## 実行条件

- Cloudflare Workersまたは自前サーバー／Docker上のGoバックエンドで実行する。READMEのGo起動例はLinux/macOSとWindowsを示し、既定では127.0.0.1:8080で待ち受ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cloudflare Workersでは、リポジトリをフォークしてCloudflareにGitHub連携で取り込み、ビルドコマンドに `npm run build`、デプロイコマンドに `npm run deploy` を設定する。デプロイ後 `/setup` を開き、README記載のbindingとSecretを設定して管理者を作成する。Go版ではReleasesから利用環境向けビルドを取得し、Linux/macOSは `./polaris --data-dir ./data`、Windowsは `.\polaris.exe --data-dir .\data` で起動する。

## 変更履歴

- 2026-12-31: 初回登録
