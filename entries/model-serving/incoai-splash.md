---
name: "Splash"
genre: "model-serving"
url: "https://github.com/incoai/splash"
flags: ["unverified"]
risk_notes: "投稿の「無料」「何もマシン外へ出ない」はREADMEだけでは確認できない。初回実行ではモデルと対応するdraftをダウンロードすると記載されており、エージェント全体の通信や料金条件もREADMEからは確定できない。"
repo: "incoai/splash"
stars: 4914
forks: 537
open_issues: 410
size_kb: 23598
language: "C++"
created: "2026-09-18"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2123298979274203354"]
fetched_at: "2026-12-24T19:37:07.071571+00:00"
---

# Splash

## 出来ること

- Apple silicon向けのローカル推論エンジン。READMEでは、OpenAI互換・Anthropic互換APIやClaude Code、Codexなどのコーディングエージェントから利用できるとしている。

## 目的・背景

- モデルを中心に設計したApple silicon用のローカル推論エンジンとして説明されている。DFlash2 speculative decoding、Metalカーネル、continuous batching、自動メモリ管理を組み合わせるとREADMEに記載。

## 依存関係

- READMEはHomebrewによるCLIの導入手順を示している。モデル実行には対応するモデルが必要で、初回はモデルと対応draftをダウンロードすると記載。

## 実行条件

- READMEのQuick startではApple M3以降、macOS 26.4以降を案内。必要メモリはモデルにより異なり、16 GB・24 GB向けのモデル案内もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install incoai/tap/splash` を実行し、`splash serve --model unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M` でモデルを起動。Ready表示後、別のターミナルで `splash claude` または `splash codex` を実行する。

## 変更履歴

- 2026-12-24: 初回登録
