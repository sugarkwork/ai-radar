---
name: "CVSVGD"
genre: "other"
url: "https://github.com/ZhangGroup-MITChemistry/CVSVGD"
repo: "ZhangGroup-MITChemistry/CVSVGD"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-16"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 34
archived: false
flags: ["unverified"]
risk_notes: "入力された投稿抜粋はAI創薬週報で、CVSVGDとの関連を確認できない。READMEに記載された内容は確認したが、投稿とこのリポジトリの関係は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:24:38.698291+00:00"
---

# CVSVGD

## 出来ること

- CV空間でSVGDを実行し、Parslを使ってmean-force samplingを並列化する。READMEにはOpenMM向けの設定・利用例と、解析的なdouble-well toy model、alanine dipeptide、alanine tripeptideの例が挙げられている。

## 目的・背景

- 自由エネルギー面の探索を目的とする手法として説明されている。

## 依存関係

- Python 3.10以上、torch、Parslが必要。OpenMM samplerを使う場合はOpenMMが任意依存関係として記載されている。

## 実行条件

- READMEの導入手順はGitHubからcloneし、pip install -e .を実行する方法。OpenMM利用時はCV定義、OMMSamplerPropertiesによるシミュレーション設定、Parsl Configを定義し、SVGDEngineに渡す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `git clone https://github.com/ZhangGroup-MITChemistry/CVSVGD.git cvsvgd && cd cvsvgd && pip install -e .`。利用例は `examples/` にあり、READMEではOpenMM用の設定をSVGDEngineへ渡す流れが示されている。

## 変更履歴

- 2026-12-27: 初回登録
