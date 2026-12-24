---
name: "TerpPilot"
genre: "agent-framework"
url: "https://github.com/OnlyTerp/TerpPilot"
repo: "OnlyTerp/TerpPilot"
license: "Apache-2.0"
stars: 287
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
forks: 33
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 21597
archived: false
flags: ["unverified"]
risk_notes: "READMEはMac版を「新しく、機能が少ない」と説明しているが、Mac版の機能・利用条件・料金の詳細は提示されたREADME本文から確認できない。投稿のMac版に関する主張は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2136092031172964706"]
fetched_at: "2026-12-24T19:03:28.706548+00:00"
---

# TerpPilot

## 出来ること

- Windows上で音声指示を受け、開いているアプリやタブを操作する音声アシスタント。画面への描画、他のAIエージェントへの作業委任、定型操作やリマインダーなどをREADMEで紹介している。短いコマンドはAIモデルなしで動くと説明されている。

## 目的・背景

- PCを操作しながら使えるオープンソースの音声アシスタントとして説明されている。READMEは、操作中もマウスを利用できること、送信・投稿・購入・インストール・削除の前に確認を求めることを記載している。

## 依存関係

- ClaudeまたはChatGPTのプラン、APIキー、あるいはOllama・LM Studio・llama.cpp・vLLMで使うローカルモデルのいずれかを選ぶ構成。ローカル音声機能も選択肢として記載されている。

## 実行条件

- README記載の基本条件はWindows 11。ローカルモデル用GPUは24 GBが最適とされ、モデル用に約17 GB、セットアップ全体で約3 GBのディスク容量が案内されている。Macには別のネイティブアプリがあるが、READMEでは新しく機能が少ないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellで `irm https://raw.githubusercontent.com/OnlyTerp/TerpPilot/main/get.ps1 | iex` を実行する方法、またはリポジトリのZIPを展開して `install.cmd` を起動する方法がREADMEに記載されている。セットアップ後は `start.cmd` を起動し、Ctrl+Alt+Lで会話を開始・終了する。

## 変更履歴

- 2026-12-24: 初回登録
