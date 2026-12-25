---
name: "Is Multimodal Robustness Really Multimodal? Auditing and Matching Modality Utility under Text Degradation"
genre: "article"
url: "https://arxiv.org/abs/2612.39838"
published: "2026-11-15"
flags: ["unverified"]
risk_notes: "性能向上は論文著者による実験結果の報告であり、独立した再現・検証は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/arnaudmercier/status/2136582146705740177"]
fetched_at: "2026-12-25T23:44:55.107836+00:00"
---

# Is Multimodal Robustness Really Multimodal? Auditing and Matching Modality Utility under Text Degradation

## テーマ

- テキスト入力が劣化したとき、マルチモーダルモデルのタスク性能だけでは、視覚・音声など各モダリティを実際に有用に使えているか分からないという問題を扱う。

## 著者の主張

- 著者らは、固定した参照モデルについて完全入力・視覚なし・音声なしの予測誤差を同じ劣化発話上で比較し、サンプルごとの教師信号を作るRUMI（Robustness-Utility Matching via Interventions）を提案する。視覚情報の保持、音声情報の抑制、およびクリーン経路の教師信号でモデル本来の融合予測器を学習させる。論文の要旨では、CMU-MOSIとCMU-MOSEIで劣化適応DCAFの改善、とくに強いマスキング時の改善、3種類のASR転写ソースを使った条件でユーティリティなし・ランダム選択の対照法を上回ったと報告している。参照経路は学習後に破棄され、推論は元の単一パス構造を保つという。これらは著者による報告である。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、要旨、投稿日を確認。論文内の詳細な実験条件や結果の独立再現はこの確認では検証していないため、性能主張は著者報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.39838

## 変更履歴

- 2026-12-25: 初回登録
