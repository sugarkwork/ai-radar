---
name: "AI Comic Factory"
genre: "image-gen"
url: "https://github.com/jbilcke-hf/ai-comic-factory"
repo: "jbilcke-hf/ai-comic-factory"
license: "Apache-2.0"
stars: 1373
language: "TypeScript"
created: "2023-08-25"
updated: "2025-10-30"
forks: 320
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3589
archived: true
flags: ["unverified"]
risk_notes: "READMEの説明では、複製後すぐに動く単一構成ではなく、フロントエンド、バックエンド、LLM、SDXLなど複数のコンポーネントが必要で、ローカルや独自モデルで動かすにはコード変更が必要です。リポジトリはアーカイブ済みです。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124187584481915139"]
fetched_at: "2026-12-26T15:45:36.124089+00:00"
---

# AI Comic Factory

## 出来ること

- READMEでは、プロンプトからAI漫画を作成するプロジェクトとして紹介されています。LLMの接続先として Hugging Face Inference API、Inference Endpoint、OpenAI、Groq、Anthropic の設定例があり、パネル画像のレンダリング先として Inference API、Inference Endpoint、Replicate、VideoChain、OpenAI が挙げられています。

## 目的・背景

- READMEは、フロントエンド、バックエンド、LLM、SDXLなど複数のコンポーネントを使う構成で、プロジェクトを複製しただけではすぐに実行できないと説明しています。

## 依存関係

- READMEに記載された構成要素はフロントエンド、バックエンド、LLM、SDXLなどです。LLM・画像レンダリングのプロバイダーや認証情報は設定によって異なります。具体的な依存パッケージ一覧は、このREADMEには示されていません。

## 実行条件

- READMEのローカル実行説明では、`.env.local` に選択したLLM・レンダリングエンジンと認証情報などを設定します。独自のローカルモデル、クラウドホストモデル、または独自モデルを使う場合はコード変更が必要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env` の既定設定を確認します。
2. `.env.local` を作り、利用するLLMエンジン、モデル、必要なAPIキーまたはエンドポイントURLを設定します。
3. レンダリングエンジンと必要な認証情報を設定します。
4. READMEの説明どおり、複数コンポーネントを用意して実行します。READMEには一括複製だけで即時実行できる手順や完全なVideoChainの手順は記載されていません。

## 変更履歴

- 2026-12-26: 初回登録
