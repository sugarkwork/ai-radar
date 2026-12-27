---
name: "Pi Extensions"
genre: "coding-agent"
url: "https://github.com/99percentpeople/pi-extensions"
repo: "99percentpeople/pi-extensions"
license: "MIT"
stars: 31
language: "TypeScript"
created: "2026-06-07"
updated: "2026-12-25"
forks: 8
open_issues: 2
commits_30d: 62
commit_cadence: "daily"
commits_90d: 69
size_kb: 17876
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131645360736977000"]
fetched_at: "2026-12-27T13:21:45.462638+00:00"
---

# Pi Extensions

## 出来ること

- Pi coding agent向け拡張を必要なものだけ個別に導入できる。READMEには、バックグラウンドタスク、PTY操作、PowerShellアダプター、SSHリモート作業、Todo機能などが掲載されている。各アクティブ拡張は個別に公開・バージョン管理される。

## 目的・背景

- 一括導入型の拡張セットではなく、必要な機能を選んで追加するためのコレクション。

## 依存関係

- Background TasksのPTY機能はnode-ptyを使用する。互換性のあるネイティブバイナリがない環境ではC/C++ツールチェーンが必要になる場合がある。

## 実行条件

- Pi coding agent向け。WindowsでPiのbashツールとBackground Tasksの両方にPowerShell構文を使う場合はPowerShell Adapterを追加する。SSH RemoteにはOpenSSH、ssh2、またはカスタムのリモートシェルを利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例：`pi install npm:@99percentpeople/pi-background-tasks` でバックグラウンドタスク拡張を導入する。Todo拡張は `pi install npm:@99percentpeople/pi-todo`。WindowsでPowerShellアダプターを導入する場合は `pi install npm:@99percentpeople/pi-pwsh-adapter`。

## 変更履歴

- 2026-12-27: 初回登録
