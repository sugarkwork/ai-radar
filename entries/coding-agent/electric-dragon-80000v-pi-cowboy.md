---
name: "pi-cowboy"
genre: "coding-agent"
url: "https://github.com/electric-dragon-80000v/pi-cowboy"
repo: "electric-dragon-80000v/pi-cowboy"
license: "MIT"
stars: 75
language: "TypeScript"
created: "2026-10-06"
updated: "2026-12-25"
forks: 3
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 27961
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132007735478632486"]
fetched_at: "2026-12-27T05:09:15.550559+00:00"
---

# pi-cowboy

## 出来ること

- Piから大きな作業を複数の小さなタスクに分け、バックグラウンドエージェントへ並列に委任できます。各エージェントは個別のターミナルペインと copy-on-write Git worktree で動作し、作業状況の確認や介入、完了後の報告確認、ブランチのマージ、後片付けができます。READMEではPi、Claude Code、OpenCode、Codexなどのハーネスを同じセッションで組み合わせられると説明されています。

## 目的・背景

- タスクを小さく分けてエージェントごとに独立した作業場所を使うことで、並列作業と個別レビューを行うためのPi向けオーケストレーターです。ディスク使用量を抑える仕組みとして copy-on-write worktree を説明しています。README記載のディスク使用量比較は、macOS上の特定のGitリポジトリでの作者提示値であり、一般環境での独立測定ではありません。

## 依存関係

- READMEの要件はLinuxまたはmacOS、herdr 0.8以降と有効化されたherdrのPi連携です。macOSでcopy-on-write worktreeを使う場合はpython3が必要です。copy-on-write対応ファイルシステムとしてmacOSのAPFS、LinuxのBTRFSまたはZFSが挙げられています。ext4ではworktreeのmaterializationがcheckout方式にフォールバックすると説明されています。

## 実行条件

- READMEのインストール例は `pi install npm:pi-cowboy` です。Gitリポジトリ内で `pi` を実行すると自動的に有効になると記載されています。READMEが明記する対応OSはLinuxとmacOSです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 要件を満たす環境で `pi install npm:pi-cowboy` を実行します。
2. Gitリポジトリ内でPiを起動し、分割したい作業を依頼します。
3. 必要に応じてエージェントのペインを確認・操作し、完了報告をレビューします。
4. 変更を取り込む場合はエージェントのブランチをレビューしてマージし、完了後にエージェントのリソースをクリーンアップします。

## 変更履歴

- 2026-12-27: 初回登録
