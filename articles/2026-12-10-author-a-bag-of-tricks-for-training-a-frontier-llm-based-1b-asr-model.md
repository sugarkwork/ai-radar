---
name: "A Bag of Tricks for Training a Frontier LLM-Based 1B ASR Model"
genre: "article"
url: "https://arxiv.org/abs/2612.15931"
published: "2026-12-10"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/ArxivSound/status/2131738456611225661"]
fetched_at: "2026-12-27T08:52:12.358239+00:00"
---

# A Bag of Tricks for Training a Frontier LLM-Based 1B ASR Model

## テーマ

- 約1Bパラメータ規模のLLMベース英語音声認識モデルについて、エンコーダ事前学習、教師ありファインチューニング（SFT）、強化学習（RL）の構成と設計比較を記録した論文。

## 著者の主張

- 著者らは、音響エンコーダをCTCで事前学習し、アダプターとデコーダをSFTで調整した後、負のWERを報酬とするGRPOでRL後学習する流れを説明している。例えば、エンコーダでは80次元log-mel特徴量、10 msフレームシフト、AdamW、ピーク学習率2e-4とcosine decayを記載。RLでは各発話につきK=8の候補をサンプリングし、温度やKL正則化、SpecAugmentを比較している。これらの設定・効果は論文中の著者報告であり、独立に再現・検証された結果ではない。

## 裏取り・注意点

- arXivの一次資料で本文と設定を確認。論文は英語ASRに範囲を限定し、公開ベンチマーク上の結果やアブレーションを報告している。記載された学習手順はナレッジとして参照できるが、計算資源・データ・実装条件を含めた実用性や再現性はここでは確認していない。ページ上の現行タイトルは投稿文のタイトル表記と異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文: https://arxiv.org/html/2612.15931v2

## 変更履歴

- 2026-12-27: 初回登録
