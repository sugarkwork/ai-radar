---
name: "workout.cool"
genre: "other"
url: "https://github.com/Snouzy/workout-cool"
repo: "Snouzy/workout-cool"
license: "MIT"
stars: 8761
language: "TypeScript"
created: "2025-06-11"
updated: "2026-12-10"
forks: 771
open_issues: 41
commits_30d: 25
commit_cadence: "daily"
commits_90d: 26
size_kb: 10172
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「器材や部位を選ぶと計画を自動生成」「動作を動画で解説」「一括で使えるDocker」といった詳細は、確認したREADMEでは裏付けられません。READMEには計画作成・進捗追跡、エクササイズの説明と動画デモ、CSVインポート、Dockerでの開発環境起動手順があります。投稿の「無料」はREADMEのオープンソース表記だけではサービス利用条件まで確認できないため、料金条件は不明です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136951438702219398"]
fetched_at: "2026-12-26T23:28:00.200241+00:00"
---

# workout.cool

## 出来ること

- フィットネス向けのトレーニング計画作成と進捗追跡、説明や動画デモを含むエクササイズデータベースを備えるとREADMEに記載されています。CSV形式のエクササイズデータをインポートする手順もあります。

## 目的・背景

- 作者は、以前参加していたworkout.lolの継続が難しくなった後、新しい実装としてworkout.coolを作ったと説明しています。

## 依存関係

- README記載の前提条件はNode.js v18以上、pnpm v8以上、Dockerです。Dockerなしで進める場合はPostgreSQLを用意する手順が記載されています。

## 実行条件

- READMEのDocker手順は、リポジトリを取得し、環境変数ファイルを用意して `make dev` を実行する流れです。手動手順では依存関係をインストールし、環境変数ファイルとPostgreSQLを設定してマイグレーション後に `pnpm dev` を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CSVインポートは、READMEに示された列形式に合わせてファイルを用意し、`pnpm run import:exercises-full /path/to/your/exercises.csv` を実行します。サンプルCSVを使う例として `pnpm run import:exercises-full ./data/sample-exercises.csv` も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
