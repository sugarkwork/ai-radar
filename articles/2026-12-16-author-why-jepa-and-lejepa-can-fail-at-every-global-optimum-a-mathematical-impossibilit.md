---
name: "Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning"
genre: "article"
url: "https://arxiv.org/abs/2612.26987"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2133879739123478706"]
fetched_at: "2026-12-23T12:04:32.910860+00:00"
---

# Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning

## テーマ

- Tianhao Chen（PearsEVO）による予測表現学習の理論研究。独立に変化する背景とタスク因子を持つ定常過程を構成し、学習した表現の予測しやすさと外部タスクの情報保持が一致しない条件を調べる。

## 著者の主張

- 指定した白化スカラー自己予測と、固定バッチサイズで期待SIGRegを用いる二視点LeJEPAでは、構成した有限モデルの全大域最適解が背景のみを保持する。入力からの分類精度は99%で、最適表現からは1%。最小損失をわずかに上回る同一損失で990,001種類の分類精度が可能とする。読出しノイズ、Lipschitz制約、固定未来ターゲットも分析し、LeWorldModelとSADLの機構に対する反例を提示する。

## 裏取り・注意点

- 論文本文と著者のGitHub READMEで対象目的関数と有限反例を照合した。Lean 4による形式化は有限反例、精度の格子、リスク端点などが対象で、連続分布に関する一部の議論は解析的証明に依存する。SADLの結果は特定の供給ペナルティと順方向の目的関数に関するもので、停止勾配を含む学習動態の収束は示していない。実際の動画モデルでの失敗頻度や既存ベンチマーク全般への適用は未確認。実用性・再現性は独立に検証していない。著者は証明・Lean形式化・原稿作成にAIの支援を利用したと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv v1：https://arxiv.org/abs/2612.26987
本文：https://arxiv.org/html/2612.26987v1
論文からリンクされた証明・数値確認用リポジトリ：https://github.com/jsmy-CTH/why-jepa-can-fail

## 変更履歴

- 2026-12-23: 初回登録
