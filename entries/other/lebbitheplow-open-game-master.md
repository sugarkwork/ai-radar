---
name: "Open Game Master"
genre: "other"
url: "https://github.com/Lebbitheplow/open-game-master"
repo: "Lebbitheplow/open-game-master"
license: "MIT"
language: "TypeScript"
created: "2026-07-17"
updated: "2026-12-21"
forks: 60
open_issues: 56
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1036778
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく登録です。実機での動作、再現性、記載された効果は独立検証していません。README本文の入力が途中で切れているため、最短手順や追加の依存関係・実行条件は確認できません。"
stars: 186
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134243545137418494"]
fetched_at: "2026-12-21T22:53:31.343820+00:00"
---

# Open Game Master

## 出来ること

- READMEによると、Open Game Masterはローカルマシンでマルチプレイヤーまたはソロの5eキャンペーンを遊ぶためのAIゲームマスターです。ナレーターにはllama.cpp、Ollama、LM Studio、vLLMなどのローカルモデル、OpenAI・OpenRouter・OpenAI互換エンドポイントのAPIキー、またはCodex、Grok Build、Claude Code、opencode、PiなどのCLIエージェントを選べます。READMEは、サーバー側エンジンがルール処理を行い、モデルによるゲーム状態の変更はサーバー検証済みツール経由だと説明しています。

## 目的・背景

- READMEは「ナレーターが数値を所有しない」設計として、ダイス、HP、呪文スロット、状態異常、死亡トラックをバックエンドで計算・制限し、AIを物語やNPCの創作に使う方針を説明しています。これはREADMEの設計・機能説明であり、独立した実測結果ではありません。

## 依存関係

- READMEに挙げられたAI接続方法は、llama.cpp、Ollama、LM Studio、vLLMなどのローカルモデル、OpenAI・OpenRouterまたはツール呼び出し対応のOpenAI互換API、あるいはCLIエージェントです。画像生成には任意でComfyUI、OpenAIキー、またはCodex/Grok Buildエージェントを使えると記載されています。個別構成の追加依存関係は、提供されたREADME本文から確認できません。

## 実行条件

- READMEにはNode 22以上のバッジがあり、アプリの状態はローカルSQLiteに保存されると説明されています。AI利用はオンデバイス構成のほか、APIキーまたは既存のCLIエージェントサブスクリプションを使う構成があります。OS別の要件や詳細な構成条件は、提供されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には具体的なセットアップ手順が含まれていないため、確認できません。

## 変更履歴

- 2026-12-22: 初回登録
