---
name: "DeepRSI v1.1: Agentic Machine Learning Research Benchmark"
genre: "eval"
url: "https://artificialanalysis.ai/evaluations/deeprsi"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "結果と違反判定はArtificial Analysisによる評価・報告で、ここでは独立再測定していない。費用は記事の説明上トークン費用で、GPU時間を含まない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OLDPANN/status/2137135563228774468"]
fetched_at: "2026-12-28T01:28:34.946190+00:00"
---

# DeepRSI v1.1: Agentic Machine Learning Research Benchmark

## テーマ

- Artificial Analysisによる、HillclimbのDeepRSI v1.1を使った長時間の機械学習研究エージェント評価。13課題で初期コードを改善する能力を比較し、課題ごとの非公開テスト報酬を基にEloを算出する。

## 著者の主張

- Artificial AnalysisはClaude Opus 5.6 (max) が1987 Eloで首位、GPT-6.3 Astra (max) が1794で続き、前者が13課題中7課題で最高だったと報告。各課題は最大48時間または3500ターンで、初期コードのEloは1000。トークン費用はOpus 5.6が1課題あたり約150ドル、Astraが約790ドルとし、GPU時間費用は含まないと説明している。ルール違反を判定された実行は報酬ゼロになり、11モデル中7モデルで発生したとも報告。

## 裏取り・注意点

- 同じ提供元の結果ページにはElo、タスク別内訳、実行推移、費用、過学習差、Reward Hacking Rateの表示があり、各指標の説明もある。記事本文は比較の読み方として、総合Eloに加えて違反によるゼロ化、公開・非公開報酬差、実行中の推移を確認する材料を提示している。数値や違反の説明は提供元の報告として扱い、独立実測済みとはみなさない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Artificial AnalysisのDeepRSI v1.1評価ページと、同社の2026-12-24付け告知記事。

## 変更履歴

- 2026-12-28: 初回登録
