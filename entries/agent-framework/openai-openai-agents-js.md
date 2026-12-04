---
name: "OpenAI Agents SDK (JavaScript/TypeScript)"
genre: "agent-framework"
url: "https://github.com/openai/openai-agents-js"
repo: "openai/openai-agents-js"
license: "MIT"
stars: 4051
language: "TypeScript"
created: "2025-05-31"
updated: "2026-12-02"
forks: 1030
open_issues: 28
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 42909
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:57:43.437677+00:00"
---

# OpenAI Agents SDK (JavaScript/TypeScript)

## 出来ること

- JavaScript/TypeScriptで複数エージェントのワークフローを構築できるSDK。READMEには、ツールやガードレールを設定したエージェント、エージェント間の委譲とハンドオフ、サンドボックス上で動くエージェント、音声対話向けRealtime Agents、セッション履歴管理、実行トレーシングが挙げられている。

## 目的・背景

- READMEでは、軽量でありながら複数エージェントのワークフローを構築でき、OpenAI APIなどをサポートするプロバイダー非依存のフレームワークと説明されている。

## 依存関係

- READMEの導入例では `npm install @openai/agents zod` を使用する。テキストエージェントとサンドボックスエージェントでは `OPENAI_API_KEY` をサーバー環境に設定するよう案内されている。ブラウザーのRealtime利用では、サーバーで短命のエフェメラルトークンを作成して `session.connect(...)` に渡す。

## 実行条件

- README記載の対応環境はNode.js 22以降、Deno、Bun。Cloudflare Workersは `nodejs_compat` 有効時の実験的サポート。サンドボックス例の `UnixLocalSandboxClient` はmacOSとLinux向けで、Windowsでは `DockerSandboxClient` またはホスト型サンドボックスクライアントを使うよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install @openai/agents zod` で導入し、`Agent` と `run` を `@openai/agents` から読み込む。`new Agent({ name, instructions })` でエージェントを作成し、`await run(agent, 'Write a haiku about recursion in programming.')` のように実行、`result.finalOutput` を参照する。テキストエージェントではサーバー環境に `OPENAI_API_KEY` を設定する。

## 変更履歴

- 2026-12-04: 初回登録
