---
name: "t3-importer"
genre: "coding-agent"
url: "https://github.com/mLupine/t3-importer"
repo: "mLupine/t3-importer"
license: "MIT"
stars: 5
language: "Rust"
created: "2026-12-26"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 459
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137544955845587216"]
fetched_at: "2026-12-28T15:12:49.396953+00:00"
---

# t3-importer

## 出来ること

- 公式READMEでは、Claude Code、Codex、OpenCode、Antigravity、Grok Buildの既存セッションをT3 Codeへ取り込むRust CLIと説明されています。プロジェクトやworktree、スレッド情報、タイムライン、サブエージェント、添付、設定などを対象とする取り込み内容が列挙されています。これらはREADMEに記された機能説明で、個別環境での動作を独立に確認したものではありません。

## 目的・背景

- 複数のコーディングツールにある過去のセッション情報をT3 Codeへ移すための、非公式コミュニティツールです。READMEによるとT3 Codeのローカル `userdata/statev2.sqlite` データベースへ直接書き込みます。

## 依存関係

- READMEにはRust CLIであること、LinuxではRustと同梱SQLite 3.55.0（FTS5）を使うことが記載されています。その他の依存関係は、提示されたREADMEの範囲では確認できません。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windowsです。macOSは作者が稼働中の `t3 serve` とWebSocket購読を使ってローカル検証したと説明し、LinuxはCI対象、Windowsは未テストの実験的対応とされています。テスト対象のDBスキーマ移行番号は163〜188で、通常は未テストの新しいスキーマへの書き込みを拒否します。READMEは大量移行前に `--backup ~/.t3/backups` でバックアップするよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、大量移行の前に `--backup ~/.t3/backups` を指定してバックアップするよう案内しています。提示されたREADME部分にはインストールや通常の取り込みコマンドの手順が含まれていないため、ここでは確認できたバックアップ上の注意のみ記載します。

## 変更履歴

- 2026-12-28: 初回登録
