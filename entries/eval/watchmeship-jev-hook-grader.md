---
name: "Calibrated Ad Hook Grader (Jev / /v1/systemone Starter Kit)"
genre: "eval"
url: "https://github.com/watchmeship/jev-hook-grader"
repo: "watchmeship/jev-hook-grader"
license: "unknown"
stars: 1
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 19
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できていません。評価の精度や「LLM score inflation」を抑える効果は独立検証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133193140974538816"]
fetched_at: "2026-12-25T23:29:20.114927+00:00"
---

# Calibrated Ad Hook Grader (Jev / /v1/systemone Starter Kit)

## 出来ること

- 広告フックを `/v1/systemone` 経由で二段階評価し、順位付けするPythonスターターキット。READMEによると、Stage Aでは10件単位のバッチで「Scroll-Stopping Attention」と「Conversion Pull」の相対四分位と心理的ドライバーラベルを選び、Stage Bでは最大25候補をペア比較する。3つの対照フックによる2つの判別ゲートもあり、ゲート失敗時は `UNTRUSTWORTHY` として終了コード1を返す。

## 目的・背景

- READMEは、自由形式の1〜10採点では高得点に偏りやすいという課題に対し、相対選択、ペア比較、対照フックの判別ゲートを使う構成を説明している。この課題認識や評価効果はREADMEの記述で、独立した精度検証は確認できていない。

## 依存関係

- READMEには「standard library only, no `pip install` needed」とある。Jevのホステッド利用または `/v1/systemone` 互換のローカルサーバーを使う方法が記載されている。

## 実行条件

- README記載の要件はPython 3.9以上。ホステッドTypeSafe Jevを使う例では `TYPESAFE_API_KEY` を設定する。ローカルサーバーを使う例ではbase URLとモデル名を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python3 setup.py` で対話式セットアップを行うか、`python3 grade_hooks.py --input sample_hooks.json --dry-run` でドライランを実行する。ホステッド実行例は `TYPESAFE_API_KEY` を設定して `python3 grade_hooks.py --input sample_hooks.json --output hooks_scores.json`。手動設定はREADMEからリンクされた `GUIDE.md` を参照する。

## 変更履歴

- 2026-12-25: 初回登録
