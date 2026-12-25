---
name: "Physically Based API"
genre: "link-asset"
url: "https://github.com/AntonPalmqvist/physically-based-api"
flags: ["unverified"]
risk_notes: "レンダリング用Shader ballは別途CC BY 4.0。データベースのCC0とは利用条件が異なる。lenses.jsonはREADMEではv2.3予定とされている。"
repo: "AntonPalmqvist/physically-based-api"
stars: 494
forks: 20
open_issues: 8
size_kb: 337875
language: "JavaScript"
created: "2021-11-17"
updated: "2026-12-22"
archived: false
license: "CC0-1.0"
commits_30d: 11
commits_90d: 48
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123370719664820667"]
fetched_at: "2026-12-25T01:39:30.315724+00:00"
---

# Physically Based API

## 出来ること

- 材質、カメラ、光源の物理ベース値をJSONプリセットとして利用できる。APIからデータベースの更新にアクセスできる。

## 目的・背景

- CGツールに物理ベース値を組み込むためのデータを提供する。READMEにはBlender Remote Asset Libraryや各種DCC向けの外部実装例も掲載されている。

## 依存関係

- JSONデータの利用に必要なソフトウェア依存関係はREADMEに記載されていない。

## 実行条件

- API利用時はAPIへのネットワーク接続が必要。配布JSONはリポジトリ内から取得できる。対応OSやBlenderの必須バージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: データベースはCC0 1.0。レンダリング用Shader ballはCC BY 4.0。（出典: https://github.com/AntonPalmqvist/physically-based-api）
商用利用: データベース内容の商用利用、改変、再配布が可能。Shader ballには別ライセンスが適用される。（出典: https://github.com/AntonPalmqvist/physically-based-api）
クレジット表記: データベースはCC0 1.0で帰属表示不要。Shader ballはCC BY 4.0。（出典: https://github.com/AntonPalmqvist/physically-based-api）
対応ファイル形式: v2の配布データはmaterials.json、lightsources.json、cameras.json。lenses.jsonはv2.3予定の記載。（出典: https://github.com/AntonPalmqvist/physically-based-api）

## 最短手順

- 1. リポジトリのdeploy/v2からmaterials.json、lightsources.json、cameras.jsonの必要なファイルを取得する。2. 利用するCGツール側で値をプリセットに対応付ける。3. 更新情報が必要ならhttps://api.physicallybased.info/v2のドキュメントを参照する。

## 変更履歴

- 2026-12-25: 初回登録
