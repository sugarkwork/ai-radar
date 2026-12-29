---
name: "ShapeScript"
genre: "3d-motion"
url: "https://github.com/nicklockwood/ShapeScript"
flags: ["unverified"]
risk_notes: "App Store版でアプリ内課金によって解除される機能の詳細と料金、Blenderとのデータ互換性は添付READMEでは不明。"
repo: "nicklockwood/ShapeScript"
stars: 441
forks: 26
open_issues: 2
size_kb: 57661
language: "Swift"
created: "2019-11-11"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2125763973744341274"]
fetched_at: "2026-12-29T16:35:19.266269+00:00"
---

# ShapeScript

## 出来ること

- 2Dパスの押し出しや回転によって立体を作り、CSGで形状を結合・減算できる。Mac版Viewerは外部テキストエディタで編集したソースの変更を監視し、表示をリアルタイムに更新する。

## 目的・背景

- ShapeScriptは3D形状の作成と操作を目的とした、スクリプトとマークアップを組み合わせた言語。Swift製の3DモデリングライブラリEuclidを基盤とし、ShapeScriptで作成した形状はEuclidを使ってSwiftでも再現できるとREADMEは説明している。

## 依存関係

- ShapeScriptはEuclidを基盤とする。Mac版Viewerには組み込みエディタがなく、任意の外部テキストエディタを使う。

## 実行条件

- READMEによると、macOS 10.15以降、iOS 14以降で動作し、ビルドにはXcode 14以降が必要。Linux向けCLIのビルド済みバイナリはx86_64 Ubuntuがサポート対象。リポジトリのViewerはApp Store版の機能縮小版で、App Store版は無料だが一部機能の解除にアプリ内課金がある。実機での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースページからmacOS用のビルド済みViewerを入手して開き、Fileメニューで新規ドキュメントを作るか、Helpメニューのサンプルを開く。Editメニューの「Open in Editor」（Cmd-E）で外部エディタを開いて編集すると、READMEによればViewerが変更を追跡して表示を更新する。手順の実用性・再現性は未確認。

## 変更履歴

- 2026-12-29: 初回登録
