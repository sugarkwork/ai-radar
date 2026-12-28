---
name: "Instagram Marketing Skills for Claude Code and Codex"
genre: "coding-agent"
url: "https://github.com/sergebulaev/instagram-skills"
repo: "sergebulaev/instagram-skills"
license: "MIT"
stars: 1100
language: "Python"
created: "2026-07-02"
updated: "2026-12-23"
forks: 209
open_issues: 6
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 29
size_kb: 4382
archived: false
flags: ["unverified"]
risk_notes: "機能説明と手順はREADME上の作者の記述で、実際の動作や再現性は未確認。日本語対応はREADMEから確認できない。Publora連携には外部サービス接続が必要とされるが、料金・利用条件は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AIExplorerTim/status/2125380196807356686"]
fetched_at: "2026-12-28T09:52:27.551632+00:00"
---

# Instagram Marketing Skills for Claude Code and Codex

## 出来ること

- READMEでは、キャプション作成、カルーセル構成、Reelsのフック分析、ハッシュタグ案、文章のAIらしさの監査、週間コンテンツ計画、他媒体投稿のInstagram向け再構成、プロフィール監査、Apify経由のニッチ・プロフィール情報取得を行う9スキルを説明している。画像や動画そのものは利用者が用意する。これらはREADMEに記載された機能で、動作は未確認。

## 目的・背景

- Claude CodeとCodexをInstagram向けのコンテンツ作成支援に使うためのスキル集。READMEは、投稿内容を下書きして利用者の承認を待つ流れを説明している。

## 依存関係

- READMEはClaude Code、Codex、agentskills.io形式のSKILL.mdを読むエージェントでの利用方法を掲載している。Audience InsightsはApify経由でデータを読む説明がある。メディアのアップロードと予約投稿を行う場合はPubloraへの接続が任意で必要とされる。

## 実行条件

- README掲載の導入先はCodex CLI、Claude.ai（web）、Claude Desktop（Mac / Windows）、Claude Code（CLI / VS Code / JetBrains）、OpenClaw、Hermes Agent、およびskills CLI経由のエージェント。投稿には画像または動画が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIでは `codex plugin marketplace add sergebulaev/instagram-skills` を実行し、続けて `codex plugin add instagram-skills@instagram-skills` を実行する。READMEには他の対応環境向けの導入手順も掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
