---
name: "Asynq"
genre: "other"
url: "https://github.com/hibiken/asynq"
flags: ["unverified"]
risk_notes: "READMEではv0.x.xの間に公開APIが変更される可能性と、一部のLuaスクリプトがRedis Clusterに非互換である可能性を明記している。"
repo: "hibiken/asynq"
stars: 13901
forks: 1005
open_issues: 300
size_kb: 8028
language: "Go"
created: "2019-11-15"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136169284992970858"]
fetched_at: "2026-12-25T05:23:42.603241+00:00"
---

# Asynq

## 出来ること

- Redisを介してタスクをキューに追加し、ワーカーで並行処理するGoライブラリ。READMEは実行保証を少なくとも1回と説明している。スケジューリング、失敗時の再試行、ワーカー障害時の復旧、優先度付きキュー、重複排除、定期タスクを提供する。Web UIとCLIでキューやタスクを確認・操作できる。

## 目的・背景

- メール送信や画像処理などの作業をバックグラウンドに分離し、複数のワーカーに分散する用途。処理結果が重複して反映されないよう、ハンドラー側の冪等性を考慮する必要がある。

## 依存関係

- GoとRedisが必要。READMEはRedis 4.0以上を指定している。Prometheusとの連携はキューメトリクスの収集・可視化に利用できる。

## 実行条件

- READMEは直近2バージョンのGoをサポート対象としている。RedisサーバーをローカルまたはDockerコンテナで起動する。Redis Clusterでは一部のLuaスクリプトに互換性の懸念がある。v0.x.xではメジャーバージョンを変えずに公開APIが変更される可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトのディレクトリを作り、`go mod init github.com/your/repo` を実行する。
2. `go get -u github.com/hibiken/asynq` で依存関係を追加する。
3. Redisを起動する。
4. タスクの型、ペイロード、ハンドラーを定義する。
5. `asynq.NewClient(asynq.RedisClientOpt{Addr: "127.0.0.1:6379"})` でクライアントを作り、`Enqueue` で投入する。遅延実行には `asynq.ProcessIn` または `asynq.ProcessAt` を指定する。

## 変更履歴

- 2026-12-25: 初回登録
