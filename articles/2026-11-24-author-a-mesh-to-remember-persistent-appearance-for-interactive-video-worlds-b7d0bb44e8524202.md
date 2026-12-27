---
name: "A Mesh to Remember: Persistent Appearance for Interactive Video Worlds"
genre: "article"
url: "https://arxiv.org/abs/2611.32445"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "40 FPS、メモリ使用量、再訪時の一貫性などは論文著者の実験報告。独立した実機検証は確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131403637121253813"]
fetched_at: "2026-12-27T16:02:16.211338+00:00"
---

# A Mesh to Remember: Persistent Appearance for Interactive Video Worlds

## テーマ

- 粗い未テクスチャメッシュを手掛かりに、操作可能な映像世界の見た目を継続させる因果的な映像レンダラー M2R（Mesh to Remember）の研究論文。各オブジェクトの座標系でメッシュ表面をセルに分け、生成した特徴を記憶して、表面が再び見えたときに取り出す方式を説明している。

## 著者の主張

- 著者らは、初期画像とメッシュのレンダリングを条件として映像を生成し、見えているセルごとに最初と最新の観測トークンを記録すると説明する。セルはオブジェクト座標系にあるため、オブジェクトが移動・変形しても見た目の記憶が追従する。各エージェントは個別の短期キャッシュを持ち、サーフェスメモリは共有する。論文は合成データのみで訓練したモデルが実スキャンやコーディングエージェント作成の世界にも転移し、720pで40 FPS、長時間ロールアウトでGPUメモリ45 GiB未満だったと報告している。これらは著者による説明・実験報告。

## 裏取り・注意点

- arXiv本文の「Geometry Conditioning」「Surface Memory」「Multiple agents」に、メッシュのラスタライズ、セルへの割当、生成後の特徴記録、再訪時の読出し、複数エージェントでの共有が記載されている。論文は2026-11-24投稿。性能や比較結果は論文内の著者実験として扱い、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（HTML版）: https://arxiv.org/html/2611.32445v1
論文情報・投稿日: https://arxiv.org/abs/2611.32445
著者のプロジェクトページ: https://research.nvidia.com/labs/sil/projects/m2r/

## 変更履歴

- 2026-12-27: 初回登録
