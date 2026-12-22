---
name: "书童 Pagekin（旧称 AI Novel Writer）"
genre: "other"
url: "https://github.com/EthanYoQ/Pagekin"
repo: "EthanYoQ/Pagekin"
license: "GPL-3.0"
stars: 3488
language: "TypeScript"
created: "2026-06-20"
updated: "2026-12-22"
forks: 426
open_issues: 32
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 180903
archived: false
flags: ["unverified"]
risk_notes: "README は Linux をプレビュー扱いとしています。投稿には Windows・macOS 対応とありますが、Linux の提供状況は投稿に記載されていません。README にある機能・効果の説明は作者側の記述で、独立実測ではありません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122632588368224570"]
fetched_at: "2026-12-22T20:26:15.586195+00:00"
---

# 书童 Pagekin（旧称 AI Novel Writer）

## 出来ること

- 公式 README は、章ごとのブループリント、人物や関係の章別状態、期限付き伏線を使い、各章に必要な情報を組み立てて長篇小説の執筆を支援すると説明しています。AI の草稿を原稿と比較して採用する版を作者が決める設計とも説明されています。これらは README に記載された機能・設計の説明です。

## 目的・背景

- README は、長篇執筆を一括生成に任せず、作者が各段階を判断する方針を掲げています。作品はローカルに保存し、利用者がモデルを選んで接続する構成です。

## 依存関係

- モデルは利用者が設定します。README は OpenAI 互換、OpenAI Responses、Gemini、Anthropic の各プロトコルと、Ollama のローカルモデルを挙げています。クラウドモデルの利用料は各サービス提供者との契約によるとしています。

## 実行条件

- README 記載の対応先は Windows と macOS、ならびにプレビュー版の Ubuntu 24.04 x64 です。Windows は x64、macOS は Apple Silicon と Intel 向けのインストーラーが案内されています。Windows インストーラーはコード署名なし、macOS インストーラーは Developer ID 署名・公証なし、Linux の deb は署名なしでアプリ内更新もないと README に記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式 GitHub Releases から利用する OS のインストーラーを取得します。Windows では `winget install --id EthanYoQ.Pagekin --exact --source winget` も案内されています。
2. 設定画面でサービス提供者、モデル名、API キーを入力するか、Ollama のローカルアドレスを設定します。
3. 作品を新規作成し、「設定 → 構成 → ブループリント → 本文」の順で進めます。

これは公式 README に掲載された手順です。実用性・再現性は独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
