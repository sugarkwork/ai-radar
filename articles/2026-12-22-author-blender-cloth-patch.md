---
name: "Blenderアドオン Cloth Patch：焼いた布の短い乱れを修正する手順"
genre: "article"
url: "https://vfx-desk.com/articles/cloth-patch"
published: "2026-12-22"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138684102555677158"]
fetched_at: "2027-01-01T08:18:03.353959+00:00"
---

# Blenderアドオン Cloth Patch：焼いた布の短い乱れを修正する手順

## テーマ

- ベイク済み布などの短い乱れを補正するBlenderアドオン Cloth Patchについて、紹介記事が説明する修正手順、対象素材、制約をまとめる。対象はアドオンそのものではなく本記事。

## 著者の主張

- 記事の説明では、乱れた頂点を選び、乱れの前後にある正常なフレームを指定して修正方法を選ぶ。動かしたくない頂点をロックし、Blender内で元の動きとプレビューを比較してから、正常な前後フレームを含む短いAlembicクリップを書き出す。対象としてベイク済み布、キー付きメッシュ、Alembicキャッシュを挙げ、各フレームで三角形と頂点順が同じである必要があるとしている。

## 裏取り・注意点

- 紹介記事の公開日は2026-12-22。手順・対応条件の一次資料として作者のitch.io商品ページを確認した。配布者はBlender 5.3.1、Apple silicon搭載macOSでのテスト、オフライン動作、GPL-3.0-or-laterを記載。商品ページは修正結果を最終ショットへ組み込む前に確認するよう案内している。紹介記事の作例やアドオンの実機動作は独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESKの記事: https://vfx-desk.com/articles/cloth-patch
作者の配布ページ: https://worksbienstudios.itch.io/cloth-patch

## 変更履歴

- 2027-01-01: 初回登録
