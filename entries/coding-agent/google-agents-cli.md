---
name: "Google Agents CLI"
genre: "coding-agent"
url: "https://github.com/google/agents-cli"
repo: "google/agents-cli"
license: "Apache-2.0"
stars: 6482
language: "Python"
created: "2026-04-08"
updated: "2026-12-02"
forks: 746
open_issues: 13
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 14
size_kb: 14549
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:16:22.533412+00:00"
---

# Google Agents CLI

## 出来ること

- コーディングエージェント向けのCLIとスキルを提供し、ADKエージェントの作成、既存プロジェクトの拡張、評価、Google Cloudへのデプロイ、Geminiへの登録などを支援する。CLIはコーディングエージェントなしでも利用できる。

## 目的・背景

- READMEでは、各種CLIやサービスを個別に習得せずに、コーディングエージェントを使ってGoogle Cloud上のエージェントを構築・評価・デプロイするためのツールとして説明されている。

## 依存関係

- README記載の前提条件はPython 3.11以降、uv、Node.js。

## 実行条件

- ローカルでの作成・実行・評価にはGoogle Cloudは不要とされ、GeminiをADKで実行する場合はAI Studio APIキーを利用できる。デプロイやクラウド機能にはGoogle Cloudが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `uvx google-agents-cli setup`。スキルだけを追加する場合は `npx skills add google/agents-cli`。導入後、対応するコーディングエージェントからエージェント作成を依頼するか、CLIコマンドを直接実行する。

## 変更履歴

- 2026-12-04: 初回登録
