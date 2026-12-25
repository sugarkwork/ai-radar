---
name: "A current AI model on used 2018 graphics cards: what we learned"
genre: "article"
url: "https://proprietarylegal.com/research/volta-v100-old-gpus-new-model.html"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "GPU構成・速度・検証結果は記事内で著者が報告した値で、この記事だけでは独立再現を確認できない。対象記事は8枚構成の測定を中心に説明し、12枚構成は別のビルド記録へ案内している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123630922599747740"]
fetched_at: "2026-12-25T09:47:07.599671+00:00"
---

# A current AI model on used 2018 graphics cards: what we learned

## テーマ

- 中古のNVIDIA Tesla V100で大規模なオープンモデルを動かした著者の構成概要、測定結果、失敗例と検証上の教訓。

## 著者の主張

- 著者は、8枚構成での速度や長文処理性能、3種類の構成の違い、変更の試行結果を報告している。また、変更前に合否基準を定め、判定できない結果は未決とし、回答比較の検査器の不備を発見して修正したと述べる。これらは記事中の著者による報告。

## 裏取り・注意点

- 記事には、V100を4枚単位で接続する構成、モデル分割と圧縮の概要、検証手順の具体例がある。ベンチマーク値や修正後の結果を独立に再現した証拠はこの記事内では確認できない。著者自身も、参照モデルとの一致度は個々の回答品質を保証しないと注意している。12枚構成の詳細は別のビルド記録に案内されており、本記事の主な測定対象は8枚構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://proprietarylegal.com/research/volta-v100-old-gpus-new-model.html)（著者 Nick Mermiges、PLI Labs、2026-11-18）。

## 変更履歴

- 2026-12-25: 初回登録
