---
name: "Samvada（agent-bus）"
genre: "agent-framework"
url: "https://github.com/anantduggal/samvada"
repo: "anantduggal/samvada"
stars: 3
forks: 1
open_issues: 0
size_kb: 1079
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136015475314483211"]
fetched_at: "2026-12-24T19:28:53.329101+00:00"
---

# Samvada（agent-bus）

## 出来ること

- Claude Code、Codex、その他シェルを使えるエージェント間で、ローカルのテキストファイルを使ってメッセージと共有タスクを扱う。READMEには、優先度や先行タスクを指定する例、受信箱への送信、ボード表示の例が掲載されています。

## 目的・背景

- エージェント間の回答を人がウィンドウ間でコピーする手間を減らし、複数エージェントのメッセージとタスクを共有するためのツールとして説明されています。サーバーやアカウントは使わず、メッセージとタスクをローカルファイルに保存するとREADMEにあります。

## 依存関係

- READMEによると単一のPythonファイルで、macOSまたはLinuxとPython 3.9以降が対象です。エージェント側にはシェル利用と `~/.agent-bus` への書き込み権限が必要とされています。

## 実行条件

- README記載の導入方法はインストーラー、`uv tool install`、`pipx install` です。Codexでは `codex --add-dir ~/.agent-bus` でディレクトリを追加する例が示されています。Claude Codeではコマンド許可の設定または実行時の許可が必要と説明されています。異なるエージェント間で共有する場合は、同じバス上のエージェントが互いのメッセージに基づいて動作し、全員がバス上の情報を読めるため、信頼できるエージェントだけを接続するようREADMEが注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、ツールをインストールし、各エージェントで `agent-bus join NAME --here` を実行します。Claude Codeでは案内された `agent-bus wait` をバックグラウンドで動かす手順も示されています。参加後は `agent-bus send --to NAME "メッセージ"` で送信できます。タスクは `agent-bus task add --owner NAME --pri P0 "内容"` のように登録し、`--after T1` で先行タスクを指定する例があります。メッセージは相手の受信箱ファイルに記録され、相手が実行中でなくても送信後に残るとREADMEにあります。

## 変更履歴

- 2026-12-24: 初回登録
