---
name: "ima2-gen"
genre: "image-gen"
url: "https://github.com/lidge-ai/ima2-gen"
repo: "lidge-ai/ima2-gen"
license: "MIT"
stars: 957
language: "TypeScript"
created: "2026-04-21"
updated: "2026-12-26"
forks: 153
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 509245
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:29.492560+00:00"
---

# ima2-gen

## 出来ること

- READMEによると、ima2-genはローカルで動く画像・動画生成ランタイム兼スタジオ。GPT、Grok、Gemini、NovelAI、ComfyUIなどのプロバイダーを接続でき、ブラウザー、Macアプリ、CLI、コーディングエージェントから利用できる。画像の生成、結果からの分岐、注釈、消去、背景切り抜き、透過付きエクスポートを案内している。

## 目的・背景

- 画像・動画の生成ワークフローをローカル環境にまとめ、各生成結果にプロンプト、時間、設定を保持して再利用できるようにすることをREADMEで説明している。投稿の「6つのGrok Bot」という構成はREADMEでは確認できない。

## 依存関係

- npm経由で導入する場合はNode.jsを利用する。READMEはNode.jsの最低バージョンをバッジで示しているが、提示されたREADME本文では具体的な数値を確認できない。生成には利用者が接続するプロバイダーまたは登録済みComfyUIワークフローを使う。

## 実行条件

- npm利用では `npm install -g ima2-gen` の後に `ima2 setup`、`ima2 serve` を実行する手順がある。MacアプリはApple Silicon向けとして案内され、Windows・Linuxではnpmまたはワンラインインストーラーを案内。生成プロバイダーの認証・利用条件は選択先に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `npm install -g ima2-gen`、`ima2 setup`、`ima2 serve` を実行する。CLIで画像を生成する例として、`ima2 models`、`ima2 defaults set image oauth/gpt-6-luna`、`ima2 gen "a clean product photo of a red guitar pedal"` がREADMEに掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
