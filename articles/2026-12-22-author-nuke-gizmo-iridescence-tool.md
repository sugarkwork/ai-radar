---
name: "Nuke用 gizmo「Iridescence Tool」の機能と設定手順"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-iridescence-tool"
published: "2026-12-22"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138685071729258968"]
fetched_at: "2027-01-01T07:32:51.303386+00:00"
---

# Nuke用 gizmo「Iridescence Tool」の機能と設定手順

## テーマ

- Nuke用gizmo Iridescence Toolの機能、CG・実写素材での設定手順、利用時の注意点を紹介する。

## 著者の主張

- 記事は、面の向きに応じて色相が移る虹色の光沢をコンポジットで加え、脚や触角など細い部分への効果を弱められると説明している。CG向けにはレンダーパスを入力し、法線レイヤーとspecularまたはreflectionのレイヤーを指定する。amount 0.2、coverage 2、bands 0から始め、intensity boostや方向、hue per turnを調整する手順を掲載。実写素材では法線パス、デプス、または輝度を使う設定例もある。

## 裏取り・注意点

- 記事に掲載された手順と機能説明は、作者Kenneth AuによるNukepediaの配布ページでも確認できる。配布ページはNuke 14.0以降対応、v2.2と記載し、同様のCG・実写向けクイックスタートと注意点を掲載している。Nukepediaはこの効果を薄膜の物理計算ではなく、見た目を調整する効果と説明している。記事・配布ページの記載を確認したもので、配布物を取得した実機動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/nukepedia-iridescence-tool
作者本人の配布ページ・手順: https://www.nukepedia.com/tools/gizmos/colour/iridescence-tool/

## 変更履歴

- 2027-01-01: 初回登録
