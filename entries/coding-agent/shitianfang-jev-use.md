---
name: "jev-use"
genre: "coding-agent"
url: "https://github.com/shitianfang/jev-use"
repo: "shitianfang/jev-use"
license: "MIT"
stars: 89
language: "JavaScript"
created: "2026-09-19"
updated: "2026-09-22"
forks: 14
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 11321
archived: false
flags: ["unverified"]
risk_notes: "READMEのデモや性能数値は作者が示す実行結果であり、独立した実測ではない。実用時の性能・再現性は未確認。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/GitTrend0x/status/2121958989474766997"]
fetched_at: "2026-12-19T06:11:35.517688+00:00"
---

# jev-use

## 出来ること

- Claude Code、Codex、piで、文章出力が不要な判断をJevに委ね、文章作成が必要な場合はLLMへ引き継ぐ。READMEには、シェルコマンドの判定ゲート、コンテキスト圧縮、方向選択などのデモが掲載されている。README上の数値は作者が示すデモ結果で、独立した測定ではない。

## 目的・背景

- LLMに文章作成を任せつつ、素早い判断が必要な処理をJevに担当させる連携を提供する。

## 依存関係

- READMEは判断経路にランタイム依存関係がないと説明している。インストールにはnpxを使い、Jevの利用にはTypeSafe、OpenRouter、またはVercel AI GatewayのAPIキーを環境変数に設定する方法が記載されている。キーなしのドライランにはJEV_BACKEND=mockを指定する。

## 実行条件

- README記載のセットアップは `npx -y jev-use install`。利用するプロバイダーに応じて `TYPESAFE_API_KEY`、`OPENROUTER_API_KEY`、または `AI_GATEWAY_API_KEY` を設定する。接続設定の確認には `npx -y jev-use doctor` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. エージェントが実行される環境に、利用するプロバイダーのAPIキーを設定する（キーなしのドライランでは `JEV_BACKEND=mock`）。
2. `npx -y jev-use install` を実行する。
3. `npx -y jev-use doctor` で設定を確認する。

## 変更履歴

- 2026-12-19: 初回登録
