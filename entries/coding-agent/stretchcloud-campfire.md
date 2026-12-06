---
name: "Campfire"
genre: "coding-agent"
url: "https://github.com/stretchcloud/campfire"
repo: "stretchcloud/campfire"
license: "MIT"
stars: 120
language: "TypeScript"
created: "2026-02-23"
updated: "2026-07-08"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4594
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/stretchcloud/status/2129362181443801503"]
fetched_at: "2026-12-06T01:40:41.874530+00:00"
---

# Campfire

## 出来ること

- 公式READMEはCampfireをAIコーディングエージェント向けの共同Webプラットフォームと説明しています。複数エージェントのセッション、リアルタイム共同作業、マルチエージェント・オーケストレーション、権限投票、セッション再生、スケジュールタスク、30以上の連携機能を挙げています。

## 目的・背景

- 複数のAIコーディングエージェントをブラウザーから扱い、セッションを並行して実行するためのプラットフォームとして紹介されています。

## 依存関係

- ネイティブ実行にはBun 1.0以上と、PATH上にインストールされた対応エージェントCLIが少なくとも1つ必要です。Docker実行にはDocker 20.0以上が必要で、エージェントCLIはDockerイメージに含まれません。

## 実行条件

- README記載の実行方法はnpmパッケージ、ソースからの実行、Docker、Apple Silicon向けmacOSアプリです。macOSアプリは未公証と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmを使う場合は、READMEの手順に従ってBunをインストールし、`bunx the-campfire`を実行します。ソースから実行する場合はリポジトリをcloneし、`web`ディレクトリで`bun install`、`bun run build`、`bun run start`を順に実行します。DockerではREADME記載の`docker run`コマンドでポート4567を公開し、`campfire-data`ボリュームをマウントして起動できます。

## 変更履歴

- 2026-12-06: 初回登録
