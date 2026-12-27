---
name: "7paws"
genre: "other"
url: "https://github.com/7wdn/7paws"
repo: "7wdn/7paws"
license: "MIT"
stars: 303
language: "Rust"
created: "2026-11-22"
updated: "2026-12-18"
forks: 48
open_issues: 18
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 100
size_kb: 9507
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2137036247801438247"]
fetched_at: "2026-12-27T17:59:25.992002+00:00"
---

# 7paws

## 出来ること

- WindowsとmacOS向けの3Dデスクトップ猫。READMEでは、全体のキー入力やマウス操作への反応、猫をなでる・ドラッグする操作、呼吸音、アイドル時の動作、写真を参考にした毛色や模様のカスタマイズ、MCP経由のAIカスタマイズを説明しています。

## 目的・背景

- デスクトップ上で操作に反応する猫を表示し、毛色や模様をカスタマイズできるプロジェクトです。猫の形状はプログラム生成の3DモデルとREADMEに記載されています。

## 依存関係

- READMEによると、MCPサービスはNode.jsやPythonに依存しないstdio方式です。通常のWindows版の一部はWebView2 Runtimeが必要で、原生版は不要とされています。

## 実行条件

- README記載の対応先はWindows 10/11とmacOSです。Windowsにはx64・ARM64、macOSにはIntel・Apple Silicon向けの配布形式が記載されています。MCP連携ではアプリ内のMCPを有効にし、利用するAIクライアントに生成したstdio設定を登録して再読み込みまたは再起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOSとCPUに合う配布物を選びます。MCPを使う場合は、猫の設定から「AI 接入（MCP）」を有効にし、AIクライアントを選んで生成された設定を案内先へ貼り付け、MCP設定を再読み込みします。READMEでは写真をAIクライアントへ渡し、配色・花紋・斑紋を生成させる手順も案内しています。

## 変更履歴

- 2026-12-27: 初回登録
