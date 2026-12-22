---
name: "Turnpack"
genre: "mcp-server"
url: "https://github.com/OnlyTerp/turnpack"
repo: "OnlyTerp/turnpack"
license: "Apache-2.0"
stars: 70
language: "TypeScript"
created: "2026-11-13"
updated: "2026-11-15"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 1263
archived: false
flags: ["unverified"]
risk_notes: "性能値は作者による単一タスク・各3回の測定。一般的な改善率は不明。添付READMEではセットアップ節の全文を確認できない。shipはテストによるDB変更などの副作用を復元しない。強制終了後の復元にはサーバーの起動または呼び出しが必要と投稿に記載されているが、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_algoit/status/2121974092987580483"]
fetched_at: "2026-12-21T11:41:06.728001+00:00"
---

# Turnpack

## 出来ること

- ローカルMCPサーバー。packは検索結果の周辺コード、複数ファイル、git statusをまとめて返し、秘密ファイルをマスクする。shipは複数ファイルの編集後に指定テストを実行し、失敗時に編集を復元して出力を返す。batchはリポジトリ上で短い読み取り専用スクリプトを実行する。

## 目的・背景

- 作者は、検索・読み取り・編集・テストの依存する往復をまとめ、失敗時の編集復元を支援する目的を説明している。Claude Codeでのリネーム1件、各3回の中央値では往復6→3、時間23.4→12.7秒、費用$0.131→$0.084と報告している。独立検証は未実施。

## 依存関係

- READMEによればNode.js 22以上、ランタイム依存パッケージなし。APIキーとアカウントは不要。

## 実行条件

- stdio上のMCPに対応するクライアントを利用できる。READMEはClaude Code、Claude Desktop、Codex CLI、ChatGPTデスクトップアプリなどを対応先として挙げる。デモは一時ディレクトリにリポジトリを作成して3ツールを実行し、削除する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以上の環境で npx turnpack demo を実行する。npm配布を使わずリポジトリを指定する例は npx github:OnlyTerp/turnpack demo。いずれもREADME掲載の手順。

## 変更履歴

- 2026-12-22: 初回登録
