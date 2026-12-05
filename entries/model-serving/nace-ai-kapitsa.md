---
name: "Kapitsa"
genre: "model-serving"
url: "https://github.com/nace-ai/kapitsa"
repo: "nace-ai/kapitsa"
stars: 861
forks: 120
open_issues: 51
size_kb: 115369
language: "C++"
created: "2026-10-16"
updated: "2026-11-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119627543678464019"]
fetched_at: "2026-11-23T01:17:27.863028+00:00"
---

# Kapitsa

> 出典の確認日時: 2026-11-23 01:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Apple silicon上でQwen、Nemotron、RecursiveのFlintモデルをローカル実行する推論エンジン。opencode、Claude Code、Codex、Pi、Hermes、aider、Gooseなどのコーディングエージェントをローカルモデルで起動でき、OpenAI・Anthropic APIも提供するとREADMEに記載されています。

## 目的・背景

- コーディングエージェント向けに、Apple silicon上でモデルをローカル実行する用途を掲げています。READMEには複数モデルとMac環境でのベンチマーク値も掲載されていますが、記載値は配布者の報告です。

## 依存関係

- READMEに明示されたソフトウェア依存関係は確認できません。モデルの取得先としてNace配布のMLX・GGUF量子化モデルが案内されています。

## 実行条件

- Apple silicon搭載Mac（M1以降）とmacOS 14 Sonoma以降が必要です。READMEはLinuxとWindowsを対象外としています。モデルやビルドによって画像入力に対応しないものがあると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、Homebrewで `brew install nace-ai/tap/kapitsa` を実行し、続けて `kapitsa opencode --model 35b` を起動する方法です。READMEでは16〜24 GBのMac向けに `--model 9b` または `4b` も案内しています。

## 変更履歴

- 2026-12-05: 初回登録
