---
name: "Polyform"
genre: "other"
url: "https://github.com/EliCDavis/polyform"
repo: "EliCDavis/polyform"
stars: 245
forks: 24
open_issues: 18
size_kb: 41514
language: "Go"
created: "2019-10-11"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 65
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122502483192738281"]
fetched_at: "2026-12-22T11:04:40.165659+00:00"
---

# Polyform

## 出来ること

- 公式READMEによると、開発者やアーティスト向けのツールキットで、3Dジオメトリの読み込み、生成、編集、書き出しを扱う。2D形状からのジオメトリ生成、メッシュ変換、GLTF・OBJ・PLYなどの形式、COLMAP・OpenSFM再構成データ用ユーティリティを含む。ブラウザーで試せるデモもREADMEに案内されている。

## 目的・背景

- READMEでは、イミュータビリティ、モジュール性、プロシージャルなワークフローを重視するジオメトリツールキットと説明されている。

## 依存関係

- ソースからエディターを起動する手順では、GoとNode.js/npmを使用する。ローカル開発向けの前提としてGo 1.21以降、Node.js 20.19以降または22.12以降が記載されている。

## 実行条件

- README記載のローカル実行方法は、最新リリースをダウンロードして `polyform edit` を実行する方法、またはリポジトリで `npm install && npm run build-dev` の後に `go run ./cmd/polyform edit` を実行する方法。Nixがある場合は `nix run .#polyform edit` も案内されている。READMEによると、初回のソース取得後は `npm run build-dev` でフロントエンドをビルドしてからGoの `edit` コマンドを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Try in 30 Seconds」では、ブラウザーのLive Demoを開くか、最新リリースを取得して `polyform edit` を実行する手順が案内されている。ソースから試す場合は `npm install && npm run build-dev`、続けて `go run ./cmd/polyform edit`。

## 変更履歴

- 2026-12-22: 初回登録
