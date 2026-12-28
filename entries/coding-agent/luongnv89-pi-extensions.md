---
name: "pi-extensions"
genre: "coding-agent"
url: "https://github.com/luongnv89/pi-extensions"
repo: "luongnv89/pi-extensions"
license: "MIT"
stars: 173
language: "TypeScript"
created: "2026-05-19"
updated: "2026-12-21"
forks: 36
open_issues: 7
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 27
size_kb: 4910
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130558279302496634"]
fetched_at: "2026-12-28T21:27:28.539382+00:00"
---

# pi-extensions

## 出来ること

- READMEによると、Pi Coding Agent向けに13個の拡張、1個のスキル、8個のテーマを収録。外部モデル用provider、ステータス表示、メッセージ時刻表示、subagentパネル、advisorやdelegateツール、モデル要求・応答のログ機能などを含む。

## 目的・背景

- Piにモデルprovider、UI機能、ツール、スキル、テーマを追加するためのキュレーション済みコレクションとして説明されている。

## 依存関係

- READMEはPi Coding Agent向けとして案内し、多くの拡張はnpm経由で導入できるとしている。個別拡張の外部CLIなどの要件は各拡張READMEを参照する構成。

## 実行条件

- README記載の導入例は `pi install npm:<name>`。導入後にPiで `/reload`（または再起動）する。全収録物の一括導入にはリポジトリの `install.sh --auto` を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例として `pi install npm:statusline-pi` で個別導入し、Pi上で `/reload`。利用可能なパッケージ名と機能はREADMEのカタログを確認する。

## 変更履歴

- 2026-12-28: 初回登録
