---
name: "Agent S"
genre: "agent-framework"
url: "https://github.com/simular-ai/Agent-S"
repo: "simular-ai/Agent-S"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEはタスク入力例としてplain Englishを示すが、英語以外の自然言語への対応範囲は確認できない。"
stars: 13270
forks: 1561
open_issues: 94
size_kb: 66991
language: "Swift"
created: "2024-10-09"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:26:54.812857+00:00"
---

# Agent S

## 出来ること

- 画面を認識し、通常のデスクトップアプリやWebアプリでクリック、入力、スクロールしてタスクを進めるcomputer-use agent framework。READMEでは、macOSのSandboxでローカルOllamaモデルを選び、agentとモデル推論をMac上で実行する構成も案内している。

## 目的・背景

- 自然言語でタスクを与え、画面を操作するcomputer-use agentを提供する。ローカル実行について、READMEはMac上でのプライベートなオンデバイス利用方法を掲げている。

## 依存関係

- READMEにあるオンデバイス構成では、ローカルOllamaモデルを選択する。その他の依存関係はこのREADMEの確認範囲では特定できない。

## 実行条件

- README記載のデスクトップアプリ配布条件は、Apple Silicon搭載MacでmacOS 14以降、またはWindows 10/11 x64。macOSではSandbox on This Macを選び、ローカル推論にはOllamaとローカルモデルを使う。READMEはframeworkの対応OSとしてmacOS、Windows、Linuxも記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いAgent Sデスクトップアプリを導入し、macOSでは「Sandbox on This Mac」を選ぶ。モデル選択でOllamaとローカルモデルを指定してタスクを入力する。READMEは、この構成でagentとモデル推論をMac上で実行すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
