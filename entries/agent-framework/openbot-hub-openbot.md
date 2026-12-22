---
name: "OpenBot"
genre: "agent-framework"
url: "https://github.com/openbot-hub/openbot"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はデータがすべてローカルに保存されると説明するが、READMEは外部AIサービスへの接続を明記している。 ローカル優先だが、各AIプロバイダーへの接続や外部ページへのアクセスにはネットワークを使用する。元投稿のデータがすべてローカルに留まるという説明はREADMEと食い違う。既存のAIサブスクリプションを必ず再利用できるかは不明。ライセンスは取得情報から確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "openbot-hub/openbot"
stars: 18507
forks: 1841
open_issues: 13730
size_kb: 889971
language: "TypeScript"
created: "2026-08-12"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/zhangcheng0688/status/2121985961194315778"]
fetched_at: "2026-12-21T12:09:30.929340+00:00"
---

# OpenBot

## 出来ること

- Codex、Claude Code、Gemini、Grokなどを一つのデスクトップ画面から扱う。READMEによると、エージェントごとのセッションと作業領域、FIFOキュー、相互メッセージ、ファイル転送、ブラウザー操作を提供する。

## 目的・背景

- 複数のエージェントへの依頼、分担、進捗確認を共通の作業領域で管理するためのツール。共有チャットでは担当の指定や再割り当てができると作者は説明している。

## 依存関係

- 利用するエージェントに応じて対応CLI、Codex App Server、またはACP経由のエージェント等を使用する。外部プロバイダーへの接続条件や利用料金は選択したサービスに依存する。

## 実行条件

- macOS 13以降のApple silicon／Intel、Windows 10以降のx64、Linuxのx64／arm64に対応するとREADMEに記載。エージェントは初回同意後、個別承認なしでファイル変更、コマンド実行、ネットワーク利用が可能。信頼できるタスクに限定し、バックアップを保持する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOSとCPUに合う配布物を取得する。macOSではDMGからApplicationsへ移動、Windowsではインストーラーを実行する。LinuxではAppImageにchmod +xで実行権限を付けて起動する。初回の権限説明を確認し、対応エージェントを選んで作業を依頼する。Ubuntu 23.10以降とDebian 13ではREADME記載のAppArmorプロファイル設定が必要になる場合がある。

## 変更履歴

- 2026-12-22: 初回登録
