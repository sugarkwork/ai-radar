---
name: "ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models"
genre: "eval"
url: "https://arxiv.org/abs/2612.13170"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "性能値は論文著者の評価報告であり、ここでは独立に再現・検証していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130633581965840764"]
fetched_at: "2026-12-28T13:41:24.626467+00:00"
---

# ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models

## テーマ

- ロボット向けのアクション条件付き動画世界モデルが、見た目のもっともらしさだけでなく、入力された動作の結果をどれだけ忠実に予測できるかを扱う研究論文。

## 著者の主張

- 著者らはActRefinerを、世界モデルが既に持つアクション条件付け信号を空間的に重み付けし、動作に関係する領域へ集中させるTransformerモジュールとして提案している。最大2億パラメータで、1回の学習後に複数の世界モデルへ展開できると説明する。ActBenchは生成動画とシミュレーターのキーポイント軌跡を比較し、動作追従とアクション変更への感度を評価する。著者らは9モデルで集約スコア21.0%向上、VLA結果予測のF1が9.8%向上、方策評価の誤った成功予測が平均28.7%減少したと報告している。これらは論文中の評価結果であり、独立実測ではない。

## 裏取り・注意点

- arXiv掲載ページでタイトル、著者、2026-12-08の投稿日、要旨の方式・評価方法・数値を確認。論文本文に記載された研究内容と著者報告を要約したもので、実装環境での再現性や他条件での有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2612.13170)

## 変更履歴

- 2026-12-28: 初回登録
