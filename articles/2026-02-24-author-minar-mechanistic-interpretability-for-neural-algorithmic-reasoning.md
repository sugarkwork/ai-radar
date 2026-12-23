---
name: "MINAR: Mechanistic Interpretability for Neural Algorithmic Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2602.21442"
published: "2026-02-24"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135707495553196225"]
fetched_at: "2026-12-23T12:25:54.503240+00:00"
---

# MINAR: Mechanistic Interpretability for Neural Algorithmic Reasoning

## テーマ

- グラフニューラルネットワーク（GNN）が最短経路などのアルゴリズムを計算するとき、どのニューロンや接続が寄与するかを調べる機械的解釈手法。EAPやEAP-IGをGNNに適用し、計算回路を抽出する。

## 著者の主張

- 著者らはBellman-Fordによる最短経路計算と、最短経路・到達可能性の同時予測を分析した。回路の形成や剪定、関連タスク間での構成要素の再利用を観察したと報告している。

## 裏取り・注意点

- 論文とPNNLのREADMEで手法と実験手順を確認した。READMEではPython 3.12.3、environment.yml、学習・回路解析・描画用ノートブックを案内している。SALSA-CLRSの分散学習スクリプトは7 GPUを前提とする。著者報告の結果であり、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文 https://arxiv.org/abs/2602.21442
公式実装・README https://github.com/pnnl/MINAR

## 変更履歴

- 2026-12-23: 初回登録
