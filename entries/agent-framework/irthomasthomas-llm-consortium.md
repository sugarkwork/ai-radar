---
name: "LLM Consortium"
genre: "agent-framework"
url: "https://github.com/irthomasthomas/llm-consortium"
repo: "irthomasthomas/llm-consortium"
stars: 410
forks: 42
open_issues: 10
size_kb: 47309
language: "Python"
created: "2024-12-21"
updated: "2026-09-05"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120019377785389282"]
fetched_at: "2026-11-27T05:28:34.360756+00:00"
---

# LLM Consortium

> 出典の確認日時: 2026-11-27 05:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 複数モデルの応答を並列で集め、指定したarbiterモデルで評価・統合する。信頼度しきい値や最大反復回数を設定でき、semantic戦略では応答埋め込みのクラスタリングを利用する。幾何学的信頼度は応答の類似度を表し、回答の事実性を証明しない。

## 目的・背景

- READMEでは、複数モデルの回答を集めて合意形成するという考えに基づき、複雑な問題への回答を協調的な対話・評価・調停で作る仕組みとして説明している。

## 依存関係

- READMEは `llm` パッケージ用プラグインと説明している。semantic戦略の例では埋め込みバックエンドと埋め込みモデルを指定している。

## 実行条件

- README記載のCLI例では、モデル名、arbiter、信頼度しきい値を指定して設定を保存し、その設定名を標準の `llm -m` 構文で呼び出す。利用するモデルやsemantic戦略の構成により指定内容が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い `llm consortium save my-consortium -m o3-mini:1 -m gpt-4o:2 -m gemini-2:3 --arbiter gemini-2 --confidence-threshold 0.8` で設定を保存し、`llm -m my-consortium "質問"` で実行する。各モデルの利用設定は別途必要。

## 変更履歴

- 2026-12-05: 初回登録
