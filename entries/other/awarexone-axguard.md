---
name: "AXguard"
genre: "other"
url: "https://github.com/awarexone/AXguard"
repo: "awarexone/AXguard"
license: "MIT"
stars: 989
language: "Python"
created: "2026-09-14"
updated: "2026-11-02"
forks: 125
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1561
archived: false
flags: ["unverified"]
risk_notes: "READMEの同梱サンプルでは診断カウンターが VERIFIED=0、UNVERIFIED=12 と記載されている。README自身も検証状態を情報として示しており、検出結果の確証と混同しないこと。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2130395742250348636"]
fetched_at: "2027-01-02T00:37:09.128696+00:00"
---

# AXguard

## 出来ること

- 公式READMEによると、AXguardはソースコードをスキャンするCLI、対応コーディングエージェント向けプラグイン、承認ゲート付きMCPサーバー、任意のローカルAPIを提供する。README記載の検出は47ルールと5つの専用ハンターを用い、検出後にトリアージ、検証、攻撃経路の連結、信頼度スコアリングを行う。

## 目的・背景

- 公開前にソースコードを調べ、セキュリティ上の問題を報告して修正・リリース判定を支援するツールとして説明されている。READMEは、フル機能のペネトレーションテスト基盤ではなく、ローカルで動くプリシップ向けセキュリティゲートと位置付けている。

## 依存関係

- READMEではCLIの実行時依存関係はないとされる。MCPサーバー、ローカルAPI、開発用機能にはそれぞれ任意の追加依存関係がある。

## 実行条件

- CLIはPython 3.10以上が必要。READMEにはClaude Code、Cursor、OpenCode、Codex向けのエージェントプラグインと、共有Agent Skillsのインストール先が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手動導入手順: `git clone https://github.com/Awarexone/AXguard.git`、`cd AXguard`、`chmod +x install.sh uninstall.sh`、`./install.sh` を実行。その後 `python3 -m venv .venv`、仮想環境を有効化して `pip install -e .` を実行し、対象リポジトリに `axguard audit .` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
