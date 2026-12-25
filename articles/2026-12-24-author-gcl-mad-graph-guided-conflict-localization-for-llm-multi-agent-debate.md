---
name: "GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate"
genre: "agent-framework"
url: "https://arxiv.org/abs/2612.41017"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は独立に未確認。論文の表1では一部のデータセットで他手法が上回る。検証対象は出力フィールド単位であり、個々の誤った推論ステップの特定精度は示されていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/arnaudmercier/status/2136363702785847562"]
fetched_at: "2026-12-25T08:29:42.482742+00:00"
---

# GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate

## テーマ

- GCL-MADはLLMによる複数エージェントの議論を、検証可能な構成要素に整理する手法。Solver、Skeptical、Edge-caseの各エージェントの出力を回答・仮定・推論・不確実性・境界条件などのフィールドに分ける。グラフ構築エージェントが矛盾候補の関係と理由、信頼度を記録し、閾値を満たす辺に対応したフィールドを検証する。最後に判定エージェントが検証結果を参照し、代替回答を支持する証拠が十分な場合に回答を変更する。

## 著者の主張

- 著者らはGPT-5-miniとDeepSeek-V4-Flashを用い、GSM8K、MATH、CSQA、ARC-Challenge、MMLU-Pro、GPQAで評価したと報告している。主実験では信頼度の閾値を3、最大出力を4096トークンとし、異なる部分集合を用いて3回反復した。表1のGPT-5-miniによるMATHではGCL-MADが88.89%、3ラウンドのMADが86.00%。著者らは局所的な検証が回答修正の信頼性を高めると解釈している。

## 裏取り・注意点

- arXiv本文の2節、3節、付録Dで構成と検証手順を確認した。表1ではGPT-5-miniのCSQAでGCL-MADは88.11%、Self-Refineは88.00%、MAD-ASDは89.22%であり、全課題で最高性能とはいえない。検証対象はフィールド単位で、信頼度は確率として校正された値ではない。論文記載の実験結果は著者による報告で、独立再現は未確認。コードや実行環境の配布条件は本調査では確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv原論文の書誌情報と投稿履歴 https://arxiv.org/abs/2612.41017 。本文の方法、実験、付録 https://arxiv.org/html/2612.41017v1 。

## 変更履歴

- 2026-12-25: 初回登録
