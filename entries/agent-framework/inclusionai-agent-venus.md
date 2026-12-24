---
name: "Agent-Venus"
genre: "agent-framework"
url: "https://github.com/inclusionAI/Agent-Venus"
repo: "inclusionAI/Agent-Venus"
license: "Apache-2.0"
stars: 47
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
forks: 2
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 331869
archived: false
flags: ["unverified"]
risk_notes: "READMEは起動例を設定確認に基づくものとし、GPUでのエンドツーエンド推論は未検証としている。投稿文のベンチマーク数値・比較結果は、提示されたREADME本文では確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Yudian_Zero/status/2135968281844707605"]
fetched_at: "2026-12-24T18:01:00.780135+00:00"
---

# Agent-Venus

## 出来ること

- 公式READMEは、Agent-Venusをツール、ファイル、ブラウザー、デスクトップアプリを扱うマルチモーダルMoEエージェントモデル群と説明している。35B/3B active と125B/6B activeのモデル重みへのリンクを案内している。

## 目的・背景

- READMEは、ユーザーの依頼範囲を守りながらタスクを効率的に完了するようモデルを訓練したと説明している。能力・安全性の評価結果も掲載しているが、これらはプロジェクト側の報告であり、独立検証済みの結果としては扱えない。

## 依存関係

- 起動例はvLLMを使用する。READMEは35Bモデルに1 GPU、125Bモデルに4 GPUを想定し、BF16重みと256Kコンテキストを前提としている。GPUやホストメモリに応じて並列度とコンテキスト長を調整するよう記載している。

## 実行条件

- READMEには両モデルのvLLM起動コマンドがある。35Bは`--tensor-parallel-size 1`、125Bは`--tensor-parallel-size 4`と`--enable-expert-parallel`を指定する例。35Bでは`--trust-remote-code`を使う前にモデルリポジトリのPythonコードを確認するよう注意している。READMEの起動例は設定確認に基づき、GPUでのエンドツーエンド推論は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の対象モデルのコマンドでvLLMサーバーを起動し、別ターミナルからサーバー上のモデルを確認する。OpenAI互換クライアント向けURLと確認用コマンドは提供されたREADME本文で一部省略されているため、ここでは補わない。

## 変更履歴

- 2026-12-24: 初回登録
