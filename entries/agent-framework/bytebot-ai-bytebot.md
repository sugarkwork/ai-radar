---
name: "Bytebot"
genre: "agent-framework"
url: "https://github.com/bytebot-ai/bytebot"
repo: "bytebot-ai/bytebot"
license: "Apache-2.0"
stars: 11084
language: "TypeScript"
created: "2025-02-03"
updated: "2025-09-12"
forks: 1509
open_issues: 73
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19011
archived: true
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は3分で実行できるとする一方、公式READMEのクイックスタート見出しは2分でデプロイと記載。所要時間の主張が一致しない。 ログイン時の2FA対応はパスワードマネージャー経由とREADMEに記載。投稿のCAPTCHA自動入力、日常作業を90%削減という効果はREADMEで確認できず、未確認。READMEは「2分でデプロイ」と説明しており、投稿の「3分で実行」と所要時間が異なる。リポジトリはアーカイブ済みで、直近30日・90日のコミットは0件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131280818412896689"]
fetched_at: "2026-12-27T19:51:27.163385+00:00"
---

# Bytebot

## 出来ること

- 公式READMEによると、BytebotはUbuntuの仮想デスクトップを使うAIエージェント。ブラウザーやIDEなどのデスクトップアプリ操作、ファイルのダウンロードと整理、PDF等の処理、複数アプリにまたがるタスクに対応すると説明されている。パスワードマネージャーを使った認証と2FAにも言及がある。これらはREADMEの機能説明であり、独立した実機検証ではない。

## 目的・背景

- ブラウザーだけでなく、アプリやファイルを含むデスクトップ環境をAIに操作させ、複数段階の作業を実行するためのオープンソースプロジェクト。

## 依存関係

- Docker Composeでの起動例では、AIプロバイダーのAPIキーをdocker/.envに設定する。READMEはAnthropic、OpenAI、Geminiを例示し、LiteLLM経由でAzure OpenAI、AWS Bedrock、Ollamaなども挙げている。

## 実行条件

- READMEのクイックスタートはGitでリポジトリを取得し、Docker Composeで起動する手順。AIプロバイダーのAPIキーが必要。READMEにはUbuntu 22.04、XFCEを使うデスクトップ構成と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker Compose手順：1) `git clone https://github.com/bytebot-ai/bytebot.git`、2) `cd bytebot`、3) `docker/.env`に利用するAIプロバイダーのAPIキーを設定、4) `docker-compose -f docker/docker-compose.yml up -d`を実行。READMEは別にRailwayでのデプロイ方法も案内している。

## 変更履歴

- 2026-12-27: 初回登録
