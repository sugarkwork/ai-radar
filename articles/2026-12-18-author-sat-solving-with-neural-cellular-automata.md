---
name: "SAT Solving with Neural Cellular Automata"
genre: "article"
url: "https://arxiv.org/abs/2612.35903"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135706799298761108"]
fetched_at: "2026-12-23T12:28:39.326839+00:00"
---

# SAT Solving with Neural Cellular Automata

## テーマ

- CAssataは、論理式のリテラルに対応するセルの一部を共通の局所ルールで並列更新し、SATの解を探索するニューラルセルオートマトン。失敗した探索結果から教師信号を生成する hindsight planting と、変数を固定して部分問題を得る self-reduction sampling を紹介している。

## 著者の主張

- 著者らは、最大100変数のランダムSATで学習し、1,000変数・64,000ステップでランダム3-SATの40.1%、充足可能なk-SATの91.9%を解いたと報告している。別の時間制限付き比較ではRTX 4090で500件中498件を各1分以内に解いたとしている。

## 裏取り・注意点

- 数値は著者による実験報告。整数因数分解では学習範囲内でも解決率が低下したと報告されている。GPUとCPUの比較は使用機材や設定に依存する。unverified。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv v1、Linus Eickhoff、Ehsan Pajouheshgar、Thomas Bourgeat、Orr Paradise。https://arxiv.org/abs/2612.35903

## 変更履歴

- 2026-12-23: 初回登録
