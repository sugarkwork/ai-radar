---
name: "Bield"
genre: "other"
url: "https://github.com/manasseh-fikadu/bield"
repo: "manasseh-fikadu/bield"
license: "AGPL-3.0"
stars: 467
forks: 19
open_issues: 15
size_kb: 10627
language: "Go"
created: "2026-10-20"
updated: "2026-12-21"
archived: false
commits_30d: 95
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135099235099898144"]
fetched_at: "2026-12-22T02:16:17.279643+00:00"
---

# Bield

## 出来ること

- 公式READMEによると、BieldはTailscaleまたはHeadscaleのtailnet上にあるマシンを一覧・監視するセルフホスト型コントロールプレーンです。CPU・メモリ・ディスク・ネットワークの情報、接続状態、チェック結果、アラートを確認できます。SSH経由のブラウザー端末・ファイル管理、Dockerコンテナの参照や起動・停止・再起動、通知、ロール管理、CLIも備えると説明されています。Docker操作には作成・exec・pruneが含まれないとREADMEに記載されています。

## 目的・背景

- READMEでは、tailnet上のマシンの状態や稼働サービスを一か所で把握し、同じ画面から端末・ファイル・コンテナを扱う用途として紹介されています。

## 依存関係

- tailnetへの参加にTailscaleまたはHeadscaleを使います。Bield以外のマシンからCPU・メモリ・ディスク等を収集するには小さなbashエージェントを使うとREADMEに記載されています。端末・ファイル・Docker機能にはSSH接続を設定します。

## 実行条件

- README記載のQuickstartでは、Dockerを使う方法、Linuxサーバー上でsystemdサービスとしてインストールする方法、macOSまたはsystemdのないLinuxでリリースアーカイブを使う方法があります。Docker以外のリリースアーカイブはLinux/macOSのamd64またはarm64向けと説明されています。通常利用にはtailnetとBieldを動かすマシンが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDocker手順は、`compose.yaml`を取得し、`docker compose up -d`を実行してから`docker compose logs bield`で表示されるリンクを開き、BieldをTailscaleにログインさせる流れです。Linuxサーバーでsystemdを使う場合は、README記載の`curl -fsSL https://raw.githubusercontent.com/manasseh-fikadu/bield/main/install.sh | sudo bash`を実行します。その後、初期設定ページの案内に従い、必要に応じてエージェント、SSH、通知チャネルを設定します。

## 変更履歴

- 2026-12-22: 初回登録
