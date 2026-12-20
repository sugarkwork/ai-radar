---
name: "Why JEPA and LeJEPA Can Fail at Every Global Optimum"
genre: "other"
url: "https://github.com/jsmy-CTH/why-jepa-can-fail"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はRoll-JEPAのロボット学習実装として紹介するが、対象READMEはJEPA・LeJEPAの数学的な不可能性結果と証明検査を説明している。 元投稿のRoll-JEPAロボット実装・成功率・GPU要件は対象READMEで確認できず、掲載内容から除外。ライセンスは不明。定理は特定の分布・損失・モデルクラスに限定され、一部の解析的議論は論文に依存する。再現性は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "jsmy-CTH/why-jepa-can-fail"
stars: 26
forks: 3
open_issues: 0
size_kb: 1169
language: "Lean"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134633020338708696"]
fetched_at: "2026-12-20T22:14:47.023082+00:00"
---

# Why JEPA and LeJEPA Can Fail at Every Global Optimum

## 出来ること

- JEPA・LeJEPAの目的関数がタスク情報を失う最適解を持つ数学的な反例を調べられる。Lean 4の証明、Pythonによる数値検算、論文のLaTeXソースを収録。

## 目的・背景

- 著者は、予測しやすい背景情報がタスクに必要な情報より長く持続する有限定常過程を構成した。特定のモデルでは全観測による分類精度99%に対し、最適な表現では1%になると示している。実際の動画ベンチマークの成績を予測する結果ではない。

## 依存関係

- 証明検査にはelan、Lean 4・Mathlib 4.24.0、Python 3。数値検算にはNumPyが必要。論文のビルドにはpdfLaTeXを使用する。

## 実行条件

- READMEではGPUやモデル学習は不要とされる。証明検査の初期設定ではLakeが依存関係を取得する。メモリが限られる場合は --jobs 1 を使用する。OSの対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 数値検算はリポジトリ直下で `python -B checks/replay_paper36.py` を実行する。証明検査は `cd lean`、`lake update`、`lake exe cache get`、`lake env python -B check_paper36.py --lake-env --jobs 3 --log rerun.txt --index rerun.tsv` の順に実行する。

## 変更履歴

- 2026-12-20: 初回登録
