---
name: "CIDER: Causal Diffusion for Extreme Super-Resolution in Interactive Games"
genre: "article"
url: "https://arxiv.org/abs/2611.26963"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "論文の性能値は著者らの実験報告であり、独立した再現確認ではない。約13 FPSはNVIDIA RTX Pro 6000 Blackwell GPUでの超解像処理時間に基づく理論値で、低解像度入力のレイトレーシング時間を含まない。本文ではゲーム別LoRA適応が未見ゲームへの拡張性を制限すると説明されている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124883671895171470"]
fetched_at: "2026-12-27T14:25:58.759557+00:00"
---

# CIDER: Causal Diffusion for Extreme Super-Resolution in Interactive Games

## テーマ

- CIDERは、ゲーム映像を120pから960pへ8倍拡大する因果拡散ベースの超解像手法。現在と過去の低解像度フレームに加えて、深度とモーションベクトルを含むG-bufferを利用する。

## 著者の主張

- 著者らは、軽量な潜在投影エンコーダー、調整したデコーダー、拡散モデルの蒸留を用い、RTX Pro 6000 Blackwell GPUで約13 FPS相当を報告している。また、Cyberpunk 2077とBlack Myth: Wukongのデータを使った実験で、既存アップスケーラーより視覚品質が高かったと主張している。

## 裏取り・注意点

- 論文のアブストラクトと実験条件を確認。13 FPSは超解像処理だけの時間から換算され、入力映像のレイトレーシング時間を含まない。論文自身が、ゲーム別LoRA適応により異なる描画スタイルの未見ゲームへの拡張性が制限されると記載している。性能・画質の記述は論文著者の実験報告であり、独立実測としては確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載ページ（論文要旨、投稿日、著者）：https://arxiv.org/abs/2611.26963

## 変更履歴

- 2026-12-27: 初回登録
