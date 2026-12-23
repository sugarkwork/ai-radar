---
name: "multi-model-cheat-codes"
genre: "coding-agent"
url: "https://github.com/51bodila/multi-model-cheat-codes"
repo: "51bodila/multi-model-cheat-codes"
flags: ["unverified"]
risk_notes: "READMEの「Checked live」記載はリポジトリ作者による報告で、独立した動作確認や再現性は未確認。モデル名・プランは変更される可能性があるとREADMEにも記載されている。"
stars: 114
forks: 16
open_issues: 0
size_kb: 1609
language: "Shell"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135361124011065480"]
fetched_at: "2026-12-23T01:30:49.245699+00:00"
---

# multi-model-cheat-codes

## 出来ること

- Claude Code、Codex、Antigravity向けに、強いモデルを助言・計画役、比較的安価なモデルを作業役にする構成例と設定ファイルを提供する。Anthropic・OpenAI・Googleの資料から引用したプロンプト、制限事項、数値例も収録。

## 目的・背景

- READMEは、すべての作業に最上位モデルを使うと利用枠を消費しやすいという課題に対し、各社の資料にある複数モデル構成を使う目的を説明している。料金や利用枠の節約効果は各社およびリポジトリ作者の説明に基づく。

## 依存関係

- README記載の前提は、Claude CodeではClaude Pro以上およびClaude Code 2.1.330以降、CodexではCodexを含むChatGPTプラン、AntigravityではGoogle AI ProまたはUltra。

## 実行条件

- 通常のclaude.ai、ChatGPT、Geminiのチャットアプリでは、自身のモデル設定を変更できないとREADMEに記載。Codexではリンクを開く操作と.codexへの書き込みの許可が必要とされ、Antigravityは自身の設定を変更できないため画面上の3操作を案内する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するClaude Code、Codex、またはAntigravityに、README掲載のプロンプト「Read SETUP.md in github.com/51bodila/multi-model-cheat-codes and set up the official multi-model setup for the app you are running in. Show me the plan first.」を渡す。READMEによると、エージェントが変更計画を提示して確認を求め、設定と取り消し方法を案内する。

## 変更履歴

- 2026-12-23: 初回登録
