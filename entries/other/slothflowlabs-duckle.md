---
name: "Duckle"
genre: "other"
url: "https://github.com/slothflowlabs/duckle"
repo: "slothflowlabs/duckle"
license: "Apache-2.0"
stars: 1565
language: "Rust"
created: "2026-05-21"
updated: "2026-11-25"
forks: 122
open_issues: 83
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 112286
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2120020627050631439"]
fetched_at: "2026-11-27T05:29:59.160420+00:00"
---

# Duckle

> 出典の確認日時: 2026-11-27 05:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 作者のREADMEによると、Duckleはキャンバス上でソース、変換、検証、出力先をつないでETLパイプラインを作成し、生成SQLをDuckDBで実行します。PythonまたはSQLでの作成にも対応すると説明されています。READMEには441コンポーネントが利用可能との記載があります。

## 目的・背景

- 作者は、パイプラインを利用者自身のインフラで運用し、プレーンファイルとしてGitで管理できるETL基盤と説明しています。ローカルで作ったパイプラインをサーバーへ移して同じファイルのまま実行する用途を示しています。

## 依存関係

- READMEによると実行エンジンはDuckDBです。DuckDBは初回起動時にダウンロードされます。AIアシスタントは任意機能とされ、同梱モデルまたは利用者のOpenAI互換エンドポイントを指定する方法が記載されています。

## 実行条件

- READMEでは、Windows・macOS・Linuxに対応すると案内されています。GUIでの利用に加え、`duckle-runner serve`でヘッドレス実行し、Dockerや自分のサーバー上でスケジュール実行できると説明されています。これらはREADME記載の内容で、独立した実機検証はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、配布ページから対象OS向けバイナリを取得して起動します。初回起動時にDuckDBを導入し、キャンバスでソース・変換・出力先を接続して実行します。READMEにはソースからのビルド手順もあります。

## 変更履歴

- 2026-12-05: 初回登録
