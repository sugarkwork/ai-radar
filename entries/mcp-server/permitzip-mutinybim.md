---
name: "MutinyBIM"
genre: "mcp-server"
url: "https://github.com/permitzip/mutinybim"
repo: "permitzip/mutinybim"
license: "Apache-2.0"
stars: 154
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-03"
forks: 36
open_issues: 67
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15735
archived: false
flags: ["unverified"]
risk_notes: "READMEで未提供とされる機能がある。ホストアプリのデータを必要とする保存設定、事務所部品ライブラリ、設計制限、保存図面、Revit連携、コードスタディ、ファイル保存、組み込みエージェントは未実装。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/PermitZIPhvac/status/2119951595995615375"]
fetched_at: "2026-12-03T08:16:29.576936+00:00"
---

# MutinyBIM

## 出来ること

- READMEは、MutinyBIMをブラウザー上で使うBIMエンジンと説明している。カーネル、形状・単位・数式、同期、図面シートとPDF出力、IFC 4.3出力、計算・調整チェック、設計分野別アドオン、平面・3D・シート表示を備えるとしている。MCPツールサーバーはstdioまたはHTTPで利用でき、MCPクライアントからスクリプトなどを実行できる。README記載の説明であり、ここでは機能を独立検証していない。

## 目的・背景

- 多人数と複数のAIエージェントが同じ建築モデルを同時編集する用途を掲げ、共有カーネルに各設計分野のアドオンを接続する構成を説明している。READMEはプロジェクトを「early」と位置づけ、エンジンはあるがフルプロダクトではないとしている。

## 依存関係

- README記載のローカルデモにはNode.js 22.13以降が必要。フルスタック構成はDocker ComposeでPostgres、モデルサーバー、ローカルサインイン、エディターを起動する。

## 実行条件

- メモリ内デモはリポジトリを取得し、`npm install`、`npm run demo` の順に実行する。デモはデータベース、Docker、アカウント、キー不要とREADMEにある。データはサーバー停止時に保存されない。永続化するローカル構成はDocker Composeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以降を用意し、`git clone https://github.com/permitzip/mutinybim.git`、`cd mutinybim`、`npm install`、`npm run demo` を実行する。MCPクライアントと接続する場合の設定値や手順は、提示されたREADME抜粋では確認できない。

## 変更履歴

- 2026-12-04: 初回登録
