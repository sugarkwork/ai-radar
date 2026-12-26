---
name: "Paint-RL"
genre: "eval"
url: "https://github.com/OpenVerify-AI/Paint-RL"
repo: "OpenVerify-AI/Paint-RL"
license: "unknown"
stars: 25
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 491
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。READMEに評価結果は記載されているが、この候補資料だけでは独立した再現・実測を確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136671864852226064"]
fetched_at: "2026-12-26T10:14:50.922782+00:00"
---

# Paint-RL

## 出来ること

- Inkling-SmallまたはInkling-2-Miniを使い、テキスト指示からp5.brushのJavaScriptスケッチを生成して水彩風画像を描く学習レシピ。READMEでは、LLM-as-a-Verifierによる細粒度の報酬と、通常のLLM-as-a-Judge報酬を比較できるとしている。

## 目的・背景

- オープンエンドな描画タスクで、自己検証と強化学習を組み合わせた報酬設計を扱う。README記載の評価では、Inkling-Smallの800ステップ時点のheld-outスコアはVerifierが0.765、Judgeが0.686で、目標スコアへの到達に必要なステップ数も比較している。これらはREADMEに掲載された作者側の評価報告であり、この候補資料だけでは独立実測を確認していない。

## 依存関係

- READMEのセットアップ手順では、リポジトリ内で `pip install -r requirements.txt` を実行し、Playwright経由でChromiumをインストールする。さらに、このフォルダをインストール済みの `tinker_cookbook` recipes配下へシンボリックリンクする。

## 実行条件

- README記載の必要条件はPython 3.12と `TINKER_API_KEY`。学習・検証にはこのAPIキーが必要。既定のheld-out評価では `DEEPSEEK_API_KEY` も設定し、Kimi-K2.6をTinker API経由で使う例では `TINKER_API_KEY` のみと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリディレクトリで `pip install -r requirements.txt` と `python -m playwright install --with-deps chromium` を実行し、READMEの手順でrecipeをリンクして `TINKER_API_KEY` を設定する。Verifier報酬での学習は `python -m tinker_cookbook.recipes.paint_rl.train reward_mode=verifier max_steps=800 log_path=/tmp/paint_rl/verifier`。READMEでは `reward_mode=verifier` と `max_steps=800` が既定値としても記載されている。

## 変更履歴

- 2026-12-26: 初回登録
