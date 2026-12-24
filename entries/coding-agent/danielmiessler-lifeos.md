---
name: "LifeOS"
genre: "coding-agent"
url: "https://github.com/danielmiessler/LifeOS"
repo: "danielmiessler/LifeOS"
license: "MIT"
stars: 21062
language: "TypeScript"
created: "2025-09-08"
updated: "2026-12-13"
forks: 2620
open_issues: 357
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 14
size_kb: 520490
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2133838427204514025"]
fetched_at: "2026-12-24T18:30:34.468753+00:00"
---

# LifeOS

## 出来ること

- 利用者の目標や関心などの意図を記録し、AIに各タスクの方向性として渡すAI用の仕組み。READMEでは、出力を意図に照らして検証する機能も説明されている。これらの効果は作者による説明で、独立した実測ではない。

## 目的・背景

- READMEは、AIモデルの実行能力に対して、何を目指すかという方向付けが不足しがちだとして、意図を継続的にAIへ伝える「intent engineering」用の仕組みとしてLifeOSを紹介している。

## 依存関係

- ターミナルから導入する場合は、動作するClaude Code環境が前提で、Bunを使用する。READMEはClaude Code、Cursor、Cline、Codex、Gemini CLIなど、ファイルを読みコマンドを実行できるコーディングアシスタント経由の導入も案内している。

## 実行条件

- README記載の対応OSはmacOSまたはLinuxで、LinuxのPulseメニューバー機能は非対応、Windowsは未対応。ターミナル導入はClaude Code向けとして記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのターミナル導入例は `curl -fsSL https://ourlifeos.ai/install.sh | bash`。特定リリースを選ぶには `LIFEOS_VERSION=x.y.z` を指定できる。導入スクリプトは公開されたsha256との照合を行うとREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
