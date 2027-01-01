---
name: "pi-lockbox"
genre: "coding-agent"
url: "https://github.com/azmainadel/pi-lockbox"
repo: "azmainadel/pi-lockbox"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-11-20"
updated: "2026-11-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 34
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、エージェントのコマンドは保存した値を読み取れる。貼り付けガードは一般的な形式を対象とし、あらゆるパスワードを検出するものではない。秘密情報がモデルに届いた場合はローテーションが必要。これらはREADMEの説明であり、独立した安全性検証は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2126209433537593848"]
fetched_at: "2027-01-01T22:20:18.749363+00:00"
---

# pi-lockbox

## 出来ること

- Piが必要とする認証情報をマスク入力で受け取り、チャットに貼り付けずにコマンドから利用できるようにする。保存済みの秘密情報がコマンド出力や返信に現れた場合は、READMEの説明では `[REDACTED: NAME]` に置換する。`/secrets`、`/secrets add NAME`、`/secrets rm NAME`、`/secrets clear` で保存状態の確認、追加、削除ができる。

## 目的・背景

- APIキーやデータベースURLを会話へ直接入力することによる漏えいを減らすためのPi拡張。READMEは、秘密情報がファイルに保存され、24時間後に削除されると説明している。

## 依存関係

- Pi拡張として `pi install npm:pi-lockbox` で導入する。READMEには別途必要な依存パッケージの記載はない。

## 実行条件

- Piのインストールが必要。導入後はPiを再起動するか `/reload` を実行する。OSや対応バージョンの詳細は、提供されたREADMEには記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi上で `pi install npm:pi-lockbox` を実行し、Piを再起動するか `/reload` を実行する。必要な認証情報は表示されるマスク入力欄から入力する。保存済み項目の確認は `/secrets`。

## 変更履歴

- 2027-01-01: 初回登録
