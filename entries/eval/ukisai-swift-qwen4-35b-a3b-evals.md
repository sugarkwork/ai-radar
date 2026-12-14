---
name: "Swift-Qwen4-35B-A3B evaluation logs"
genre: "eval"
url: "https://github.com/UkisAI/Swift-Qwen4-35B-A3B-evals"
repo: "UkisAI/Swift-Qwen4-35B-A3B-evals"
license: "unknown"
stars: 10
language: "unknown"
created: "2026-12-11"
updated: "2026-12-11"
forks: 2
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 318921
archived: false
flags: ["unverified"]
risk_notes: "添付READMEだけでは評価ログの内容や再現性を独立に確認できません。投稿にある性能比較・思考トークン削減の数値は、開発者側の評価として紹介された主張であり、ここでは確認していません。ライセンスも確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/OLDPANN/status/2131965128505720946"]
fetched_at: "2026-12-14T15:39:38.830598+00:00"
---

# Swift-Qwen4-35B-A3B evaluation logs

## 出来ること

- READMEによると、Qwen4-35B-A3B BF16ベースモデルとSwift-Qwen4-35B-A3Bの評価について、サンプルごとの回答、スコア、設定、実行ログを参照できます。GPQA-Diamond、MMLU-Pro、C-Eval、IFBench、AIME 2026、LiveCodeBench、Terminal-Bench 2.1、DeepSWE v1.1、低推論努力設定の評価、GGUF量子化モデルの評価が挙げられています。

## 目的・背景

- Swift-Qwen4-35B-A3Bのベンチマーク評価ログを公開するリポジトリです。READMEは評価対象をQwen4-35B-A3B BF16ベースモデルとSwiftモデル（`attn50_mlp_scB_a75`）と説明しています。

## 依存関係

- READMEには個別の実行依存関係の説明はありません。Terminal-Bench 2.1とDeepSWE v1.1ではそれぞれHarborとterminus-2、Harborとmini-swe-agentを使用したと記載されています。

## 実行条件

- READMEには利用者が評価を再実行するための環境要件や手順は記載されていません。評価設定は別のBenchmark_configsリポジトリにあると案内されていますが、その資料は今回確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubリポジトリ内のベンチマーク別フォルダーを参照してください。READMEには、個別回答・スコア・設定・実行ログが含まれると記載されています。

## 変更履歴

- 2026-12-14: 初回登録
