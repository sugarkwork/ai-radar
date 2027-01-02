---
name: "紅の砂漠の疑似立体表現をめぐるSPOM・SSDMの考察とGodot／UE5情報"
genre: "article"
url: "https://3dnchu.com/archives/crimson-desert-spom-ssdm/"
published: "2026-04-17"
flags: ["unverified"]
risk_notes: "Crimson Desertで実際に使われている手法は記事から確定できない。記事が紹介する外部実装や効果について、この記事内の記述を超える独立検証は確認していない。記事中の追記見出しの日付と引用された投稿の日付に不整合があるため、追記時期の解釈には注意。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ymt3d/status/2044991710535819495"]
fetched_at: "2027-01-02T06:14:03.710166+00:00"
---

# 紅の砂漠の疑似立体表現をめぐるSPOM・SSDMの考察とGodot／UE5情報

## テーマ

- 『紅の砂漠』の壁面などに見られる疑似的な立体表現について、Silhouette Parallax Occlusion Mapping（SPOM）とScreen Space Displacement Mapping（SSDM）などの候補を紹介し、GodotとUnreal Engine 5での関連情報を整理した記事。

## 著者の主張

- 記事は、通常のPOMにシルエット表現を加えるSPOMの考え方と、Godot向けシェーダー、UE5での再現例を紹介している。UE5の例では、POMのUVオフセットをメッシュUVに戻して境界を判定し、Opacity Maskでシルエットをクリップするコードを掲載。著者は『紅の砂漠』がSSDMを使っている可能性を推測している。

## 裏取り・注意点

- 記事には具体的なシェーダーコードと複数の実装・考察への手がかりがあるため、手法を調べる入口として利用できる。記事はSPOM、SSDM、実際のディスプレイスメントなど複数の可能性を挙げており、ゲーム内の採用技術を確定した資料ではない。記事が挙げるフリッカリング、視点依存の破綻、深度不整合も記事内の観察・紹介として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文にはGodot ShadersのSPOM実装、UE5のチュートリアルとコード、CryEngine資料、論文、考察動画、Unity Discussionsなどへの参照がある。実装や主張の個別の条件は、リンク先資料で確認すること。

## 変更履歴

- 2027-01-02: 初回登録
