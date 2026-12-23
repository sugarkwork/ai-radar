---
name: "Blender の Cycles 拡張ビルド「Reblend」"
genre: "3d-motion"
url: "https://vfx-desk.com/articles/reblend"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事内で Blender 5.2.2 と 5.3 の記述が混在しており、対象ビルドの基盤バージョンは確定できない。マテリアル213種は配布者の申告で、現行版の収録数は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135264699570901478"]
fetched_at: "2026-12-23T22:29:45.749008+00:00"
---

# Blender の Cycles 拡張ビルド「Reblend」

## テーマ

- ガラスや液体による集光を Blender の Cycles で描くための改造ビルド Reblend を紹介する記事。レンダリング方式、マテリアル、対応環境、価格、ライセンスと制限を整理している。

## 著者の主張

- 記事は配布者の説明として、Photon Caustics、双方向レンダリング、GPU パスガイド、重なった透明物体の処理を紹介。Caustics パスを分離してコンポジターで調整でき、Asset Browser には213種のマテリアルが含まれるとしている。

## 裏取り・注意点

- 公式レンダリング資料には双方向レンダリング、GPU パスガイド、専用 Caustics パス、テクスチャへのベイク対応が記載されている。公式資料でも実験的ビルドとされ、GPU 対応は機能によって異なる。通常の Blender では Reblend 固有の拡張は利用できないと記事は説明する。記事の版表記には不一致がある。実機での動作・実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事： https://vfx-desk.com/articles/reblend （2026-12-18 公開）
開発元公式サイト・配布条件： https://reblend.app/features/bidirectional
公式レンダリング機能： https://reblend.app/rendering.html
公式操作ガイド： https://reblend.app/guide.html
配布者の商品説明： https://superhivemarket.com/products/reblend-experimental-blender-build

## 変更履歴

- 2026-12-23: 初回登録
