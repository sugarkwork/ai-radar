---
name: "HD-2D and 2.5D pixel art with billboard sprites, shadows and tilt-shift"
genre: "article"
url: "https://www.spritecook.ai/blog/hd-2d-2-5d-pixel-art-billboard-sprites"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "unverified: 記載された実装・測定値は記事著者による報告で、独立した再現確認はしていない。UnityなどGodot以外の手順は記事中で未実行とされている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/BeyondTheBoxCN/status/2137058397446906044"]
fetched_at: "2026-12-27T07:44:10.029553+00:00"
---

# HD-2D and 2.5D pixel art with billboard sprites, shadows and tilt-shift

## テーマ

- トップダウンのピクセルアートを、傾けたカメラ、カメラ向きのビルボードスプライト、形状に沿う影、グロー、チルトシフト、反射、風の揺れで2.5D／HD-2D風に見せる描画手順。

## 著者の主張

- 記事はGodot 4.6の例として、カメラを32度傾け、視点位置で270アート行・焦点距離15 m・1アートピクセル=1/32 mに設定する手順を説明する。スプライトを足元中心のカメラ向きカードにし、深度÷焦点距離で拡大縮小して画面上のピクセル寸法を保つ。影にはアルファブレンドでなくalpha scissorを使い、影描画時もカードをメインカメラ向きにする。記事にはシェーダー例、God raysの画面オーバーレイ、DOF・水面反射・風の具体値と、深度競合や影形状の崩れなどの注意点がある。著者はGodot 4.6のテストシーンで画素一致、影、風、反射等を測定したと報告している。

## 裏取り・注意点

- 記事本文は手順、コード、パラメーター、確認項目を含むため、記事そのものを技術手順の一次出典として扱う。数値やテスト結果は記事著者の記述であり、独立実測ではない。記事はUnity向けの説明を「実行していない」と明記し、Godotの影・グロー・DOF・反射の一部検証はForward+のみとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SpriteCook, “HD-2D and 2.5D pixel art with billboard sprites, shadows and tilt-shift” — https://www.spritecook.ai/blog/hd-2d-2-5d-pixel-art-billboard-sprites

## 変更履歴

- 2026-12-27: 初回登録
