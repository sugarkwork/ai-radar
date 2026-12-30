---
name: "World Models as Native Latent Action Models"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.30898"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "掲載した評価値は論文著者による特定の評価設定での報告であり、一般的なロボット性能を保証しない。プロジェクトページは今回取得できず、コードはarXivページ上で「coming soon」とされている。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2125854317508768000"]
fetched_at: "2026-12-30T15:01:21.244180+00:00"
---

# World Models as Native Latent Action Models

## テーマ

- 事前学習済み動画拡散Transformerを、動画から動作表現を推定する逆動力学モデル（IDM）と、その表現から未来を予測する順動力学モデル（FDM）の両方として使うNative LAMを提案。学習可能な dynamics registers に動画の動態を圧縮し、PAWlicyではNative LAMを動態の教師としてVLA方策を事前学習する。

## 著者の主張

- 著者らは、Native LAMの潜在動作表現がLARYの分類・制御回帰で既存LAMを上回り、新しいロボットや場面、人の手からロボットへの動作再生にも有効だったと報告している。PAWlicyはRoboTwin 2.0で平均成功率93.6%を達成し、実機2タスクでもπ₀.₅を上回ったと論文要旨に記載。これらは著者らの評価結果であり、他の環境での再現性や一般化を独立に確認したものではない。

## 裏取り・注意点

- 論文の一次資料で手法の概要、投稿日、著者によるベンチマーク主張を確認。arXivページでは実装コードが「coming soon」と案内されている。プロジェクトページは今回取得できなかったため、投稿文にある実機の個別成功率・試行回数・推論時間などはこの確認では独立に照合していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2611.30898)

## 変更履歴

- 2026-12-30: 初回登録
