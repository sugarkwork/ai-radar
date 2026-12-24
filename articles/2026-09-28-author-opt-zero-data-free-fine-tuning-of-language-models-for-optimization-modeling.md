---
name: "OPT-Zero: Data-Free Fine-Tuning of Language Models for Optimization Modeling"
genre: "article"
url: "https://arxiv.org/abs/2609.34205"
published: "2026-09-28"
flags: ["unverified"]
risk_notes: "性能・汎化に関する記述は論文著者らの実験結果の報告であり、独立検証は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136160618851811491"]
fetched_at: "2026-12-24T18:29:48.678814+00:00"
---

# OPT-Zero: Data-Free Fine-Tuning of Language Models for Optimization Modeling

## テーマ

- 最適化モデリング向けLLMを、外部の人手注釈データや教師モデル生成データなしでファインチューニングする自己対戦方式。対象問題は線形計画、整数計画、混合整数線形計画。

## 著者の主張

- 著者らは、Proposerが自然言語の問題説明・数理モデル・ソルバー実行コードを生成し、Solverが自然言語の説明だけからモデルとコードを再構成する枠組みを提示する。外部最適化ソルバーによる検証結果を報酬に使い、両役割をGRPOで交互に学習させる。論文では、注釈データを使う既存手法に匹敵する性能と、より強い汎化性能を得たと報告している。

## 裏取り・注意点

- 論文本文には役割分担、報酬設計、学習ループ、検証パイプラインの説明がある。記載された手法や性能は論文内の著者報告であり、独立した再現性・実用性は未確認。arXivページでは初回提出日が2026-09-28、v2改訂日が2026-12-23と表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび論文本文: https://arxiv.org/abs/2609.34205

## 変更履歴

- 2026-12-24: 初回登録
