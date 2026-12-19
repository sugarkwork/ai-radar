---
name: "Jeview"
genre: "other"
url: "https://github.com/andududu/jeview"
repo: "andududu/jeview"
flags: ["unverified"]
risk_notes: "READMEによると、APIキーはSQLiteに平文保存され、同じマシン上のプロセスは記録済み呼び出しの閲覧とキーを使った呼び出しが可能。ログイン機能がなく、公開アドレスの背後に置かないよう明記されている。"
stars: 69
forks: 11
open_issues: 1
size_kb: 873
language: "JavaScript"
created: "2026-09-21"
updated: "2026-09-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/GitTrend0x/status/2121958989474766997"]
fetched_at: "2026-12-19T06:11:45.691720+00:00"
---

# Jeview

## 出来ること

- Jevクライアントの接続先をJeviewに向けると、リクエストをTypeSafeへ中継し、回答を返し、呼び出しをローカルSQLiteに保存してライブマップに表示する。プロジェクト名やラベルで呼び出しをグループ化でき、Jeview-Triggerヘッダーで呼び出し同士を関連付けられる。READMEでは、Jeview自体は回答を生成しないゲートウェイと説明されている。

## 目的・背景

- Jevへの各呼び出しをローカルで見えるようにする、TypeSafe非公式の独立プロジェクト。READMEはTypeSafe AIとの提携・制作・推奨関係を否定している。

## 依存関係

- Node.js 24以降が必要。READMEはJeviewにインストールが必要な依存関係はないとしている。

## 実行条件

- README記載の起動方法は `./launch.sh`。ブラウザーを自動で開かずに起動する場合は `npm start`。起動後にビューアーのキーアイコンからTypeSafe APIキーを設定する。ポートは `--port`、データ保存先は `--dir`、Jev接続先は `--jev-endpoint` で指定できる。READMEによると127.0.0.1でのみ待ち受け、ログイン機能はない。

対応言語: 該当なし。READMEに自然言語の入力・出力機能の記載はない。（出典: https://github.com/andududu/jeview）
日本語対応: 自然言語を生成・処理する機能の記載がなく、日本語対応はREADMEから確認できない。（出典: https://github.com/andududu/jeview）

## 最短手順

- Node.js 24以降の環境でリポジトリを取得し、`./launch.sh` を実行する。ビューアーのキーアイコンからTypeSafe APIキーを設定する。JevクライアントのAPI接続先をJeviewに向ける。README記載のデフォルト接続先は `http://127.0.0.1:4777/v1/systemone`。

## 変更履歴

- 2026-12-19: 初回登録
