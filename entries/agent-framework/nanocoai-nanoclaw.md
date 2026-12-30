---
name: "NanoClaw"
genre: "agent-framework"
url: "https://github.com/nanocoai/nanoclaw"
repo: "nanocoai/nanoclaw"
license: "MIT"
stars: 31373
language: "TypeScript"
created: "2026-01-31"
updated: "2026-12-30"
forks: 12527
open_issues: 1076
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 39731
archived: false
flags: ["unverified"]
risk_notes: "入力された元投稿本文の抜粋だけでは、NanoClawが紹介された20件のプロジェクトの一つか、投稿者がどのように位置づけているかを確認できない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2138123665031971287"]
fetched_at: "2026-12-30T06:06:49.823718+00:00"
---

# NanoClaw

## 出来ること

- 公式READMEによると、NanoClawはエージェントをLinuxコンテナで実行するAIアシスタント。エージェントごとのコンテナとファイルシステム分離を提供すると説明している。既定の実行環境はAnthropicのClaude Agent SDKで、セットアップ時にCodex、Cursor、OpenCodeも選択可能。各エージェントグループごとにプロバイダーを設定できる。チャネルは必要に応じてスキルで追加する方式で、READMEにはWhatsApp、Telegram、Discord、Slack、Teamsなどの対応例が挙げられている。

## 目的・背景

- 作者は、複雑なソフトウェアに個人の環境への広いアクセスを与えることへの懸念と、理解しやすくカスタマイズしやすい小規模なコードベースを目指した理由を説明している。隔離については、アプリケーション内の許可判定だけでなくLinuxコンテナで分離する設計だと述べている。これらはREADMEに記載された作者の設計説明であり、独立した安全性評価や実機検証ではない。

## 依存関係

- READMEのQuick StartはGit、Bash、Node.js、pnpm、jq、Dockerの確認を案内し、セットアップスクリプトが不足するNode/pnpmやDockerを導入・更新する場合があると説明している。選択するランタイムやチャネルによって追加要件が変わる。

## 実行条件

- README記載の基本手順は、リポジトリをcloneし、ディレクトリに移動して `bash nanoclaw.sh` を実行すること。Linuxコンテナを利用し、Dockerデーモンへの接続が必要。WindowsではWSL2を含む環境確認を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startに従い、`git clone https://github.com/nanocoai/nanoclaw.git`、`cd nanoclaw`、`bash nanoclaw.sh` の順に実行する。セットアップはランタイムやコンテナの準備、実行環境の選択、最初のチャネル設定を案内するとREADMEに記載されている。

## 変更履歴

- 2026-12-30: 初回登録
