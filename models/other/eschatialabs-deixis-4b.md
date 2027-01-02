---
name: "Deixis-4B"
genre: "other"
url: "https://huggingface.co/eschatialabs/Deixis-4B"
model: "eschatialabs/Deixis-4B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "「家庭用GPUで運用可能」という主張について、公式記事は速度・メモリ使用量を計測していないと明記しているため、必要VRAMや実用的な実行条件は未確認。公式の共有ベンチマーク部分集合では、box 46.2%・drag 37.0%が9モデル中最高と報告される一方、clickでは4モデルが上回る。独立した公開ベンチマークではベースモデル以下の結果も報告されている。"
downloads: 353
likes: 4
created: "2026-12-07"
updated: "2026-12-19"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2130237744056348883"]
fetched_at: "2027-01-02T01:16:22.109313+00:00"
---

# Deixis-4B

## 出来ること

- 画面のスクリーンショットと指示を入力し、クリック座標、対象のバウンディングボックス、ドラッグの始点・終点、または対象が画面にないことを示すJSONを出力する。座標は画像上の0〜1,000のグリッドで表す。

## 目的・背景

- 画面上で指示された対象を位置特定するscreen grounding向けの視覚言語モデル。配布元の説明では、Deixis-4BはHolo-3.1-4Bを基に調整されている。

## 収録ファイル

- Hugging Faceのモデル配布ページに重みとモデルカードがある。配布元はコードおよび重みをApache-2.0、DeixisBenchをCC BY 4.0としている。

## 実行条件

- 公式カードはTransformersおよびvLLMでの利用例を掲載している。依存ライブラリの版や必要GPUは利用方法によって異なる。配布元の記事によると線形アテンションカーネルにはNVIDIA T4より新しいGPUが必要だが、速度・メモリ使用量の計測値は公開されていない。

対応言語: 画面指示の入力対応言語として英語、トルコ語、ドイツ語、日本語、韓国語、中国語を配布元が記載。記事では中国語を簡体字中国語として説明。（出典: https://huggingface.co/eschatialabs/Deixis-4B）
日本語対応: 日本語の画面指示入力に対応すると配布元が明記。日本語の学習画面は使用せず、英語・トルコ語・ドイツ語の学習から日本語へ転移したと説明している。（出典: https://eschatialabs.com/blog/deixis-0-8b-screen-pointing/）

## 使い方

- TransformersではAutoProcessorとAutoModelForMultimodalLMでモデルを読み込み、画像と指示を会話入力として渡して生成する。モデルカードにはvLLMでのサーバー起動例もある。画面座標出力を得る際はモデルカード記載のDeixis用プロンプト形式を使う。

## 変更履歴

- 2027-01-02: 初回登録
