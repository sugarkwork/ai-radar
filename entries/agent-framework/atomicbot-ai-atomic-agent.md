---
name: "Atomic Agent"
genre: "agent-framework"
url: "https://github.com/AtomicBot-ai/atomic-agent"
repo: "AtomicBot-ai/atomic-agent"
license: "MIT"
stars: 3640
language: "TypeScript"
created: "2026-04-21"
updated: "2026-12-09"
forks: 308
open_issues: 35
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 181778
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/ai_hakase_/status/2121559553498116121"]
fetched_at: "2026-12-14T19:40:37.059440+00:00"
---

# Atomic Agent

## 出来ること

- READMEによると、ブラウザー操作、ファイルの読み書き、承認されたシェルコマンドの実行、文書の確認、セッション間のコンテキスト保持、フォローアップのスケジュール、MCP経由の外部ツール呼び出しに対応します。ローカルモデル、クラウドモデル、またはFusionモードを使えると説明されています。

## 目的・背景

- READMEは、制御ループと状態をユーザーのマシン上で動かすlocal-firstのエージェントとして説明しています。TurboQuant llama.cppを使い、小型の量子化モデルで長い作業を行う際のメモリ使用量を抑えることを掲げています。README掲載のGAIA L1スコアはプロジェクト側の表示であり、独立した検証結果としては扱いません。

## 依存関係

- READMEにはNode.js 25.7以上とTypeScript 5.xの表示があります。また、llama.cpp対応、Tauri sidecar対応を掲げています。ローカルモデルの利用など、構成によって必要な依存関係はREADMEの抜粋だけでは網羅できません。

## 実行条件

- READMEに記載されたクイックインストール対象はmacOS、Linux、Windowsです。LinuxではDebian/Ubuntu、Fedora/RHEL系、Arch向けのパッケージ手順もあります。パッケージ版のglibc要件はREADME記載時点で2.34とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL "https://atomicagent.io/install?from=github" | sh`、Windows PowerShellでは `irm "https://atomicagent.io/install.ps1?from=github" | iex` を実行する手順がREADMEにあります。READMEは、リリース配布物のSHA-256署名検証とGitHub build-provenance attestationの確認方法も記載しています。

## 変更履歴

- 2026-12-14: 初回登録
