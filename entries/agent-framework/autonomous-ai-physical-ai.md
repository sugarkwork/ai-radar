---
name: "PhysicalAI"
genre: "agent-framework"
url: "https://github.com/autonomous-ai/physical-ai"
repo: "autonomous-ai/physical-ai"
stars: 666
forks: 92
open_issues: 123
size_kb: 1250977
language: "Rust"
created: "2026-06-04"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2134469452775542833"]
fetched_at: "2026-12-21T11:54:06.223099+00:00"
---

# PhysicalAI

## 出来ること

- READMEによれば、ロボットのセンサー・音声・関節をプログラムから扱い、AIエージェントと接続できる。Python、JavaScript、CLIを利用でき、仮想LampをMirrorで表示できる。

## 目的・背景

- AIエージェントとロボットを接続するためのオープンソースOS。プログラム間の通信にtopics、services、actionsを使用する。

## 依存関係

- Python SDKはphysical-ai-sdk==0.1.113rc8、JavaScript SDKは@autonomous-ai/physical-ai@0.1.113-rc.8を使用する。

## 実行条件

- Python 3.10以上、JavaScriptはNode.js 22以上。macOS/Linux向けCLIインストール手順とWindows向けPython SDK手順がある。READMEはロボット操作に信頼できるネットワークを使うよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linux向けREADME手順
```sh
curl -LsSf https://autonomous.ai/pai | sh
```
新しい端末を開くか、表示されたPATH設定を適用する。
```sh
pai sim --background
pai mirror
```
WindowsではPython 3.10以上で `python -m pip install physical-ai-sdk==0.1.113rc8` と案内されている。

## 変更履歴

- 2026-12-22: 初回登録
