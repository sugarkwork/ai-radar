---
name: "explorer-of-serial"
genre: "coding-agent"
url: "https://github.com/podstawek/explorer-of-serial"
repo: "podstawek/explorer-of-serial"
license: "MIT"
stars: 13
language: "Python"
created: "2026-11-21"
updated: "2026-11-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 4765
archived: false
flags: ["unverified"]
risk_notes: "READMEにある調査結果と所要時間は作者による実験報告で、独立した再現確認はしていない。作者の報告では、実験中に対象機器のCPUが停止したことがある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124718340274896923"]
fetched_at: "2026-12-27T08:45:24.436569+00:00"
---

# explorer-of-serial

## 出来ること

- OpenCodeエージェントを使い、シリアルポート経由で未知の機器を調査する実験環境を提供する。READMEによると、調査役がRaspberry PiへSSH接続して機器を調べ、別のモデルサーバー上の批評役が根拠を確認する。ネットワーク隔離用の設定、エージェント定義、実験ログ、結果、引用監査などのスクリプトが含まれる。

## 目的・背景

- 未知の機器に接続し、機器の特定、プロトコルの解析、機器上でのプログラム実行をエージェントに任せる実験。READMEでは、Motorola 68000搭載のトレーナー機を特定した実験などを作者が報告している。

## 依存関係

- OpenCode CLI、OpenAI互換のモデルサーバー2台が必要。READMEではllama.cppのllama-serverを例示している。モデルの重みは利用者が用意する。

## 実行条件

- Linux環境が必要。隔離機能を使う場合はsystemd-networkdを使用する。READMEに記載された手順では、設定ファイルと.envを用意し、必要ならjailをインストールしてからTASK_FILE=task.md ./go.shを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、config/explorer.example.jsonを自分のモデルサーバー設定に合わせて複製し、.env.exampleを.envへ複製して対象機器を設定する。隔離を有効にする場合はsudo scripts/install-jail.shを実行し、TASK_FILE=task.md ./go.shで開始する。

## 変更履歴

- 2026-12-27: 初回登録
