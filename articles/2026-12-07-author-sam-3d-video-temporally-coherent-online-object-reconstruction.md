---
name: "SAM 3D-Video: Temporally Coherent Online Object Reconstruction"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.12129"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "論文に記載された比較結果・効果は著者らの報告で、独立実測ではありません。実用上の再現性は未確認です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133140074762224066"]
fetched_at: "2026-12-26T02:54:00.819402+00:00"
---

# SAM 3D-Video: Temporally Coherent Online Object Reconstruction

## テーマ

- 単一画像から3D形状・テクスチャ・姿勢を生成するSAM 3Dを、過去フレームの情報を使って時間的に一貫した動画再構成へ拡張する研究論文。

## 著者の主張

- 論文の手法では、各フレームを前フレームの潜在表現から開始し、モデル内部から読み取った可視性を蓄積します。過去映像で観測済みと判定した形状トークンを生成中に保持し、未観測部分は現在フレームから生成する partial forcing を使います。論文は、SAM 3D本体の追加学習や追加入力を要せず、形状・テクスチャのフレーム間一貫性とcanonical orientationの安定性が向上したと報告しています。

## 裏取り・注意点

- arXiv掲載の論文本文に、可視性プローブの学習、可視性情報の蓄積、burn-inによる初期化、warm start、partial forcingの手順と評価プロトコルがあります。したがって論文自体が手法の一次資料です。論文の精度・一貫性に関する記述は著者らの実験報告として扱い、独立検証済みとはみなしません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ・本文（著者、版、公開日、手法と著者らの評価）: https://arxiv.org/abs/2612.12129
本文HTML: https://arxiv.org/html/2612.12129

## 変更履歴

- 2026-12-26: 初回登録
