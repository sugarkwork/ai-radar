---
name: "画像と音声モーダルに対応した金融特化モデル PLaMo-3-Fin-Omni-exp1 の試作"
genre: "article"
url: "https://www.preferred.jp/ja/blog/tech/plamo-3-fin-omni-exp1"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "実機での再現性は未確認。記事が示す評価値は著者による報告であり、独立実測ではない。記事では、一般画像ベンチマークが同規模の最新VLMに及ばないこと、推論時のループやOCR・音声認識の誤りなどを課題として挙げている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/_mhirano/status/2130572796946518063"]
fetched_at: "2026-12-28T20:26:53.090461+00:00"
---

# 画像と音声モーダルに対応した金融特化モデル PLaMo-3-Fin-Omni-exp1 の試作

## テーマ

- Preferred Networksによる、テキストに加えて画像と音声を入力できる金融特化モデル PLaMo-3-Fin-Omni-exp1（0.8B、8B）の試作と評価。記事は画像・音声エンコーダの構成、学習段階、推論の切り替え、評価結果、使用例と課題を扱う。

## 著者の主張

- 著者は、金融書類の画像読み取りや一部の音声認識に有用なモデルを目指し、金融書類ページの書き起こし、表セル読み取り、数値質問応答などの評価を報告している。記事中の使用例では、TransformersのAutoProcessorとAutoModelForCausalLMでモデルを読み込み、processorに画像または音声を含むメッセージを渡してgenerateする。推論なしを基本にし、推論を使う場合は enable_thinking=True とする例を掲載。OCR・書き起こし・音声認識では推論なしを推奨している。これらの性能と推奨は著者の説明・評価報告。

## 裏取り・注意点

- 記事本文で公開日、構成、コード例、評価条件、限界を確認。作者の配布ページではモデルがテキスト・画像・音声入力に対応し、日本語モデルであること、0.8B版の依存関係としてPython 3.10以上、PyTorch 2.6以上、Transformers 5.0以上などを掲載している。PLaMo Community Licenseが適用され、商用利用はライセンス確認と問い合わせが案内されている。記事の評価値は著者の報告であり、独立に再測定していない。記事自身が、一般的な画像評価で同規模の最新モデルに及ばない場合があること、音声での知識問題や音声からのツール依頼、金融知識の保持、誤読・誤認識、推論ループを課題として挙げる。

対応言語: 日本語（作者の0.8BモデルカードのLanguage(s)欄）。記事は日本語・英語の音声認識データを学習に使用したと説明するが、モデルカードが明記する対応言語は日本語。（出典: https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1）
日本語対応: 日本語対応。モデルカードの対応言語欄にJapaneseと明記。記事には日本語の画像・音声入力例があり、日本語の金融書類や音声認識の評価も記載されている。（出典: https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1）

## 出典

- [PFN技術記事](https://www.preferred.jp/ja/blog/tech/plamo-3-fin-omni-exp1)（記事本文・使用例・評価・課題）。[0.8Bモデルカード](https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1)（作者の配布ページ、要件・対応入力・ライセンス）。[8Bモデルカード](https://huggingface.co/pfnet/plamo-3-8b-fin-omni-exp1)（作者の配布ページ、利用例）。

## 変更履歴

- 2026-12-28: 初回登録
