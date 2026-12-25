---
name: "Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing"
genre: "article"
url: "https://arxiv.org/abs/2612.26249"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "性能は著者による評価。コード・モデル・データセットは論文では公開予定とされ、配布状況は未確認。プロジェクトページは取得できず、対話デモは未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133615711889301815"]
fetched_at: "2026-12-25T02:06:29.615192+00:00"
---

# Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing

## テーマ

- 未接合の二眼魚眼画像または正距円筒図法（ERP）のパノラマを入力とし、接合、深度・表面法線推定、物体単位のセグメンテーション、超解像、画像補完・拡張、物体の追加・除去、シーン説明を扱う研究。

## 著者の主張

- 著者らは13タスクを共通の枠組みで学習したと報告する。画像生成にはタスク指示付きの拡散Transformerを使い、深度や法線も画像形式で表現する。シーン説明では同一パノラマを異なる向きに再投影し、同じ説明文で学習して視点間の一貫性を促す。

## 裏取り・注意点

- arXivの要旨と論文記述で入力形式、タスク構成、共通モデルの設計を確認。近距離物体の接合では視差が問題となり、著者らは実写比較も提示する。品質改善や一貫性は著者の報告であり、独立評価は未確認。タスクごとに利用できる入力形式は異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2612.26249)（Junsong Zhangほか、2026年12月16日初稿、17日改訂）。[著者のプロジェクトページ](https://oceanwzy.github.io/Lorikeet/)は論文資料に記載。

## 変更履歴

- 2026-12-25: 初回登録
