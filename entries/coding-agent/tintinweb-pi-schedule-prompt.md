---
name: "pi-schedule-prompt"
genre: "coding-agent"
url: "https://github.com/tintinweb/pi-schedule-prompt"
repo: "tintinweb/pi-schedule-prompt"
stars: 131
forks: 37
open_issues: 9
size_kb: 5924
language: "TypeScript"
created: "2026-02-13"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121860813757555177"]
fetched_at: "2026-12-17T23:28:11.392868+00:00"
---

# pi-schedule-prompt

## 出来ること

- 公式READMEによると、Piエージェントに将来のプロンプトを予約する拡張。cron、間隔、相対時刻、ISO日時による予約に対応し、繰り返し・一度だけ・アイドル後の実行を設定できる。タスクごとに別モデルで実行する設定や、スケジュールの一覧・変更・削除機能も説明されている。これらはREADMEに記載された機能であり、独立した動作確認ではない。

## 目的・背景

- リマインダー、後回しにしたタスク、定期的な自動処理など、Piエージェントに将来のプロンプトを予約する用途を想定している。

## 依存関係

- Pi拡張として導入する。ローカルフォルダーから使う場合、Piはローカルパスのパッケージ依存関係を自動インストールしないため、パッケージディレクトリでnpm installを実行するようREADMEに記載がある。

## 実行条件

- READMEには、Piのエージェントディレクトリにジョブを保存し、プロジェクトごとの設定ファイルも利用するとある。時刻表示とcronのタイムゾーンはNode.jsの実行環境に依存し、コンテナ内でUTCになる場合はTZ環境変数を設定する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmから導入する場合は `pi install npm:pi-schedule-prompt` を実行する。ローカルフォルダーから導入する場合は、パッケージディレクトリで `npm install`、続けて `pi install .` を実行する。開発時に直接読み込む方法として、READMEは `npm --prefix /path/to/pi-schedule-prompt install` と `pi -e /path/to/pi-schedule-prompt/src/index.ts` も案内している。

## 変更履歴

- 2026-12-17: 初回登録
