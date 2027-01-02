---
name: "Video PageIndex: Deciding Where to Look in Video Understanding"
genre: "eval"
url: "https://arxiv.org/abs/2612.49580"
published: "2026-12-31"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2139198864792162361"]
fetched_at: "2027-01-02T13:11:36.306024+00:00"
---

# Video PageIndex: Deciding Where to Look in Video Understanding

## テーマ

- 長尺動画の質問応答で、限られたフレーム予算をどの時間区間に割り当てるかを扱う手法の論文。

## 著者の主張

- 著者らはVideo PageIndexを、動画をオフラインで章と短い区間に分け、各区間にタイトルと要約を付けた構造化インデックスを作成する学習不要の枠組みとして説明している。推論時にはVLMが区間説明の関連度を評価し、関連度の高い区間から密にフレームをサンプリングする。論文の要旨では、6つの長尺動画ベンチマークで一様サンプリングを上回り、8フレームでLVBench、CG-Bench、TimeScopeの一様128フレームを上回ったと報告している。これらは論文著者による評価結果の記述。

## 裏取り・注意点

- 手法と評価値の出典はリンク先の論文本文。ここでは独立した再実装や実機での再現性を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.49580

## 変更履歴

- 2027-01-02: 初回登録
