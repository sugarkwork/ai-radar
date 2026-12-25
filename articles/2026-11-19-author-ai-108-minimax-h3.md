---
name: "生成AI研究室(108) MiniMax H3の「版」と派生の地図"
genre: "video-gen"
url: "https://make-profit.net/2026/11/19/genai-lab-108-minimax-h3-derivatives-map-203-loras-230-finetunes-94-quantized-base-weights-unchanged-since-aug-5-2026-fl2va-ref2va-context-ir-regenerate-2k-categories-speed-realism-motion-camera-studi/"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "派生数・順位は著者による2026年11月19日の集計で、現在値ではない。記事には12月13日の追記があり、基盤履歴にも11月20日以降の変更がある。分類は名称・配布説明に基づき、効果と学習ツールの動作は未確認（unverified、実用・再現性未確認）。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2123365819593920608"]
fetched_at: "2026-12-25T01:14:54.046421+00:00"
---

# 生成AI研究室(108) MiniMax H3の「版」と派生の地図

## テーマ

- MiniMax H3のFL2VAとRef2VAの入力仕様、Context-IRから768p生成・2K再生成までの構成、派生LoRAの探し方と学習ツールを整理した記事。

## 著者の主張

- 著者は11月19日のHugging Face集計でLoRA 203本、微調整230本、量子化94本と報告。LoRAを高速化・蒸留、人物・質感、動き・カメラ、動作ジャンル、企業・研究、画風・年代などに分類し、DL上位20件を掲載。Fizgig、musubi-tuner、diffusion-pipe、ai-toolkitのREADME等から学習条件を比較している。

## 裏取り・注意点

- 公式READMEはFL2VAの画像0〜2枚、Ref2VAの画像最大9枚・動画と音声各最大3本・合計最大12ファイルを記載。Context-IRは公開重みに含まれずAPI提供、H3-Baseは768p、Regenerate-2Kは元の文脈と768p結果を利用すると説明する。コミット履歴には11月20日と24日の変更もあるため、8月5日以降すべて不変という表現は対象時点と変更ファイルの区別が必要。著者は重複配布を含むこと、学習ツールを実行していないことを明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事の「出典」節、MiniMaxAI/MiniMax-H3公式モデルカードおよびコミット履歴。

## 変更履歴

- 2026-12-25: 初回登録
