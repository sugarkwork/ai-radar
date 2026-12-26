---
name: "obliterate-model"
genre: "other"
url: "https://github.com/0xSero/obliterate-model"
repo: "0xSero/obliterate-model"
license: "MIT"
stars: 195
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
forks: 39
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 22
archived: false
flags: ["unverified"]
risk_notes: "READMEには対応形式やベンチマーク値の記載があるが、実行条件・依存関係の詳細は確認できない。評価値はREADME記載の作者報告であり、独立実測ではない。投稿にあるGSM8K 98.0%→98.0%はREADMEにも同じ値があるが、READMEではStock 50問、編集後50/50 exact matchと記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2133012232497725562"]
fetched_at: "2026-12-26T06:38:24.210155+00:00"
---

# obliterate-model

## 出来ること

- LLMの拒否方向アブレーションを、BF16や量子化済みのチェックポイントに対して行うAgent Skill。READMEはFP8、MXFP4、NVFP4を含むネイティブ量子化形式での編集、GPU上でsafetensorsのシャードを順に処理する方式、および量子化格子を直接更新する`grid_quant.py`を説明している。README記載の参照実行では、Chat拒否率が90%から8%、Thinking拒否率が90%から24%、GSM8Kが98.0%から98.0%。これらはREADMEに記載された作者の評価結果で、独立検証済みとは確認できない。

## 目的・背景

- READMEは、いったん高精度へ展開して重みを編集し再量子化すると、4-bit重みでは編集方向の変化が丸めで失われる問題を挙げ、ネイティブ量子化形式で編集する方法を説明している。READMEの記述では、MXFP4の方向編集の残存率は99.82%、ナイーブな方法では36.9%。この値も作者報告であり、独立実測は確認できない。

## 依存関係

- READMEからは依存パッケージの一覧を確認できない。

## 実行条件

- READMEはGPU上でシャードを処理する方式に言及しているが、必要なGPU、メモリ容量、OS、Python版などの具体的な実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は、`git clone https://github.com/0xSero/obliterate-model.git ~/.agents/skills/obliterate-model`、または`npx skills add 0xSero/obliterate-model`。実行手順や必要な設定の詳細はREADME本文に記載されていない。

## 変更履歴

- 2026-12-26: 初回登録
