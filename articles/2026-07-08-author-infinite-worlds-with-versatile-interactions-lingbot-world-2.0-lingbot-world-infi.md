---
name: "Infinite Worlds with Versatile Interactions（LingBot-World 2.0 / LingBot-World-Infinity）"
genre: "article"
url: "https://arxiv.org/abs/2607.07534"
published: "2026-07-08"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124561706453971127"]
fetched_at: "2026-12-27T04:56:43.587707+00:00"
---

# Infinite Worlds with Versatile Interactions（LingBot-World 2.0 / LingBot-World-Infinity）

## テーマ

- LingBot-World-Infinityのインタラクティブな動画世界生成方式と、推論・操作用の構成を紹介する論文。初期フレームと利用者入力から、カメラ姿勢およびテキスト指示に応じて動画を逐次生成する。

## 著者の主張

- 著者らは、Director役の視覚言語モデルが場面を解釈してイベント案を作り、Pilot役の動画生成器が遷移を描く構成を説明している。物体を指定する追跡補助モードではSAMで対象をチャンク間追跡すると記載。著者らは1時間超の連続生成で見た目の劣化が認められなかったと報告し、蒸留モデルについて720p・60fpsを主張している。

## 裏取り・注意点

- 方式と性能値は論文著者の記述であり、独立した実機検証ではない。論文自身が、コンテキストから外れた領域は再訪時に記憶から復元されず再生成されやすいこと、長時間で人物の外見や画風が変化しうること、明示的な形状・衝突表現がなく物体が交差する場合があること、リアルタイム生成にも相当な計算資源が必要なことを限界として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文（HTML本文）](https://arxiv.org/html/2607.07534v1)

## 変更履歴

- 2026-12-27: 初回登録
