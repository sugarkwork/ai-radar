---
name: "OpenTUI"
genre: "other"
url: "https://github.com/anomalyco/opentui"
repo: "anomalyco/opentui"
license: "MIT"
stars: 14254
language: "TypeScript"
created: "2025-07-21"
updated: "2026-12-18"
forks: 863
open_issues: 18
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 99244
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2132455299604984126"]
fetched_at: "2026-12-26T16:46:19.829319+00:00"
---

# OpenTUI

## 出来ること

- ターミナルUIを構築するライブラリ。flexboxによるボックスとテキストの配置、キーボード・マウス操作に対応する選択UI、入力UI、スクロール領域を提供する。動画・音声の再生、画像表示、3Dグラフィックスの描画もREADMEに記載されている。

## 目的・背景

- ターミナル上でユーザーインターフェースを構築するためのライブラリ。READMEによるとOpenCodeが本番環境で利用している。これはREADME上の作者側の説明で、独立した利用状況の検証ではない。

## 依存関係

- READMEの開発条件はBun 1.4.1以降とZig 0.17.1。利用時の依存関係は言語バインディングやパッケージによって異なるため、個別の利用ガイドを参照。

## 実行条件

- READMEに示された開発環境はBun 1.4.1以降およびZig 0.17.1。各パッケージの利用手順・実行環境はREADME記載のドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、Bun管理のプロジェクトにソースパッケージをリンクする手順として、対象プロジェクトの依存関係をインストールした後、リポジトリ直下から `./scripts/link-opentui-dev.sh /path/to/project` を実行する方法を案内している。ReactまたはSolidを使う場合は `--react` または `--solid` を追加する。

## 変更履歴

- 2026-12-26: 初回登録
