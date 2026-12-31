---
name: "Materialize"
genre: "3d-motion"
url: "https://github.com/BoundingBoxSoftware/Materialize"
repo: "BoundingBoxSoftware/Materialize"
license: "GPL-3.0"
stars: 1856
language: "C#"
created: "2018-10-24"
updated: "2024-06-24"
forks: 236
open_issues: 47
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14950
archived: false
flags: ["unverified"]
risk_notes: "生成したテクスチャの権利条件、具体的な保存形式、現行のOS要件や対応バージョンは公式資料で確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138230114659778810"]
fetched_at: "2026-12-31T20:43:43Z"
---

# Materialize

## 出来ること

- 公式サイトは、画像からゲーム向けマテリアルを作る機能と、既存テクスチャから必要なマップを生成する機能を説明している。記載されている処理はDiffuseからHeight・Metallic・Smoothness、HeightからNormal、HeightとDiffuseからNormal、NormalからEdge・Occlusion・Height、NormalとHeightからOcclusionを生成するもの。シームレスタイル化、複数形式での保存、XML形式のクリップボードコマンドによる自動化も案内されている。Uncharted Collectionで一部マップ生成に使われたとの記述は公式サイト上の作者側の報告で、独立実測ではない。

## 目的・背景

- 画像をゲーム向けマテリアルへ変換するスタンドアロンツール。公式サイトは、画像1枚からマテリアルを作る場合と、既存テクスチャから必要なマップを生成する場合を説明している。

## 依存関係

- 公式GitHubリポジトリにはUnityプロジェクトのソースコードが置かれている。公式FAQは、画像読み込みに問題が残る場合にMicrosoft Visual C++ Redistributableが必要なことがあると案内している。

## 実行条件

- 公式FAQの記載ではMac版・Linux版は提供されていない。Program Files配下にインストールした場合、画像を開く・貼り付けるために実行ファイルへ管理者権限を与えるか、別の場所へ移動する案内がある。現行のOS要件や対応バージョンの詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトの説明に沿った基本手順は、入力画像または既存テクスチャを読み込み、必要なマップ生成処理を選び、結果を保存すること。公式サイトは複数形式での保存を案内しているが、具体的な拡張子や現行版の画面操作手順は確認できない。

## 変更履歴

- 2026-12-31: 初回登録
