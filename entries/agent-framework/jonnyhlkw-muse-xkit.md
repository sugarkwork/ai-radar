---
name: "muse-xkit"
genre: "agent-framework"
url: "https://github.com/Jonnyhlkw/muse-xkit"
repo: "Jonnyhlkw/muse-xkit"
license: "MIT"
stars: 354
language: "Python"
created: "2026-12-10"
updated: "2026-12-14"
forks: 39
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 506
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能、対応チャネル、性能、テスト結果は独立検証していません。外部サービスや公開インスタンスへの依存があり、利用時点での利用可否・再現性は未確認です。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:01:46.210436+00:00"
---

# muse-xkit

## 出来ること

- 公式READMEによると、Xの投稿・コメント閲覧、アカウントのタイムライン取得、キーワード検索、トレンドや中国語圏プラットフォームのホットリスト取得などをCLIから利用できます。チャネルの状態確認用 `status` コマンドや、MCP形態も説明されています。各機能は複数の公開・外部チャネルを順に試す構成とされています。これらはREADMEの説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、X APIキーやアカウントcookieなしで、AI AgentからXを読み取り専用で利用するためのツールとして説明しています。Muse向けスキルパッケージとして案内されています。

## 依存関係

- READMEはPython 3標準ライブラリのみで追加依存なしと記載しています。一部の機能はFxEmbed、Nitter公開インスタンス、検索サービス、RSSHubなどの外部チャネルに依存すると説明されています。

## 実行条件

- README記載ではPython 3が必要です。Museへの導入にはGitでリポジトリを `~/workspace/custom-skills/muse-xkit` にcloneし、`python3 .../scripts/xkit.py status` を実行して状態を確認します。その他の技能ディレクトリ対応AgentでもSKILL.mdに従って利用できるとREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/Jonnyhlkw/muse-xkit.git ~/workspace/custom-skills/muse-xkit` を実行し、続けて `python3 ~/workspace/custom-skills/muse-xkit/scripts/xkit.py status` でチャネル状態を確認します。READMEには、表示された状態行でチャネルの稼働を確認する方法が記載されています。

## 変更履歴

- 2026-12-14: 初回登録
