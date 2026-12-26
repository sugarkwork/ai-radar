---
name: "Real-Time Neural Materials with Block-Compressed Features"
genre: "article"
url: "https://gnader.github.io/publications/2024-neural-textures.html"
published: "2024-04-23"
flags: ["unverified"]
risk_notes: "論文ページの説明を掲載内容として記録。本文中の性能値や、Assassin’s Creed MirageでのBC1採用・約30%のメモリ削減は、この著者ページでは確認できないため、ここでは論文ページの説明と区別する。実用・再現性は独立検証していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136869656044720457"]
fetched_at: "2026-12-26T20:59:46.462576+00:00"
---

# Real-Time Neural Materials with Block-Compressed Features

## テーマ

- リアルタイム描画向けに、学習した特徴をブロック圧縮テクスチャへ格納し、シェーダー内の軽量なデコーダーでPBRマテリアルを復元する手法。

## 著者の主張

- 著者ページの概要では、特徴とデコーダーを同時に学習し、学習時にBC6のデコードを模擬することで特徴を通常のBC6テクスチャとして出力できると説明している。出力はミップマップ付きテクスチャとしてエンジンからサンプリングされ、三線形サンプリング後にシェーダーでMLP推論を行い、復元したマテリアルを通常どおりシェーディングする構成。著者らは、小さなメモリ使用量と小さな計算オーバーヘッドを利点として挙げている。

## 裏取り・注意点

- 著者ページの図説明と概要で、BC6特徴の学習・出力およびシェーダー内復号の構成を確認。計算コストやメモリ使用量に関する記述は著者らの説明であり、ここでは独立した実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者ページ（Eurographics 2024、Ubisoft La Forge所属著者、論文概要・処理図）：https://gnader.github.io/publications/2024-neural-textures.html

## 変更履歴

- 2026-12-26: 初回登録
