---
name: "jev-mail-classifier"
genre: "other"
url: "https://github.com/parth-kp/jev-mail-classifier"
repo: "parth-kp/jev-mail-classifier"
license: "MIT"
stars: 25
language: "Python"
created: "2026-09-19"
updated: "2026-09-20"
forks: 7
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5586
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度・価格・精度に関する数値は作者が記載した主張で、独立した検証は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123046207379427737"]
fetched_at: "2026-12-24T06:25:17.855989+00:00"
---

# jev-mail-classifier

## 出来ること

- IMAPメールの件名と本文をJevに送り、設定した各カテゴリについて個別のyes/no判定と確率を一度の呼び出しで取得する。カテゴリごとの閾値を超えた場合、タグ付け、メール移動、フラグ、既読化、Webhook通知などの設定済みアクションを実行する。端末UIから認証情報、メールボックス、カテゴリを設定でき、`run`、`run --dry-run`、`watch`で処理できる。これらの機能説明はREADMEに基づく。

## 目的・背景

- READMEは、自由文を生成してJSONとして解析する方法に代えて、確率を直接返すJevでメールのカテゴリ判定を行う用途を説明している。作者は速度・費用面の優位性を主張しているが、記載された数値はREADME上の説明であり独立検証ではない。

## 依存関係

- Python 3.10以上。Jev APIキー（TypeSafe、OpenRouter、またはVercel AI Gatewayのいずれか）とIMAPアカウントが必要。

## 実行条件

- README記載の手順はリポジトリをcloneして`./install.sh`を実行し、セットアップウィザードでJev APIキーとIMAPログイン情報を設定する方法。設定後はプロジェクト内で`./jev-mail run`、`./jev-mail run --dry-run`、または`./jev-mail watch`を実行する。IMAPの接続先・認証方式はメール事業者の設定に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/parth-kp/jev-mail-classifier`、`cd jev-mail-classifier`、`./install.sh`の順に実行する。ウィザードでJev APIキー、IMAPログイン、メールボックス、カテゴリとアクションを設定し、`./jev-mail run --dry-run`で動作予定を確認してから`./jev-mail run`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
