---
name: "MoEShift"
genre: "model-serving"
url: "https://github.com/davide-troiani/moeshift"
repo: "davide-troiani/moeshift"
license: "MIT"
stars: 207
language: "C++"
created: "2026-10-21"
updated: "2026-12-19"
forks: 15
open_issues: 13
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 65
size_kb: 45355
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマークはMoEShift 0.1.0-alpha.12、24 GB Apple M4 Proで各構成・プロンプト1回の実行。投稿本文だけでは実行環境や再現結果を独立に確認できない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134761635982307338"]
fetched_at: "2026-12-20T23:26:53.068820+00:00"
---

# MoEShift

## 出来ること

- Apple Silicon Macで、モデルのexpertを必要に応じてSSDから読み込む推論エンジン。公式READMEはQwen4-35B-A3B GSQ-RCO IQ3_XXSについて、6,071トークンのプロンプトでprefill 739.42 tok/s、decode 37.94 tok/s、ピークRAM 2.89 GBと報告している。

## 目的・背景

- Macのメモリより大きなLLMを実行し、モデルexpertをSSDからストリーミングすることで他のアプリに使えるメモリを残すことを目的としている。これはREADMEに記載された設計目的。

## 依存関係

- 公式READMEのQuick startではHomebrewを必要としている。

## 実行条件

- Apple Silicon Mac、RAM 8 GB以上、Homebrewが必要。READMEのベンチマーク値はMoEShift 0.1.0-alpha.12を24 GB Apple M4 Proで実行した報告で、プロンプトキャッシュと投機的デコードは無効。長いプロンプト条件は6,071トークン、生成512トークン、temperature 0、thinking無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `brew install davide-troiani/moeshift/moeshift` を実行し、続けて `moeshift` を起動する。初回起動時にモデルを選択する。Qwen4-35B-A3B GSQ-RCO IQ3_XXSのプリセットは70 GBの空きSSD容量を要する。

## 変更履歴

- 2026-12-20: 初回登録
