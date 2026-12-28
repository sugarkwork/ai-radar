---
name: "SpaceXSI TypeScript SDK（@grok/sdk）"
genre: "other"
url: "https://github.com/xai-org/xai-sdk-ts"
repo: "xai-org/xai-sdk-ts"
license: "Apache-2.0"
stars: 105
language: "TypeScript"
created: "2026-08-26"
updated: "2026-12-18"
forks: 32
open_issues: 14
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 54
size_kb: 634
archived: false
flags: ["unverified"]
risk_notes: "READMEはSDKをexperimentalとし、1.0以前はインターフェースが変更される可能性があると説明しています。APIの料金や利用上限はこのREADMEでは確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137399263852171519"]
fetched_at: "2026-12-28T16:18:56.839044+00:00"
---

# SpaceXSI TypeScript SDK（@grok/sdk）

## 出来ること

- READMEでは、Responses API、画像・動画生成、Files、Batch、Voice API、トークン化、モデル・アカウント情報の取得に対応すると説明しています。ストリーミング、構造化出力、関数ツール、画像入力、ファイルアップロード、複数ターンの会話なども列挙されています。これらはREADMEに記載された機能で、個別の実行結果を独立に検証したものではありません。

## 目的・背景

- GrokをTypeScriptから利用するための公式SDKとして公開されています。READMEはexperimentalと説明し、1.0以前はインターフェースがリリース間で変わる可能性があるため、バージョンを固定して変更履歴を確認するよう案内しています。

## 依存関係

- READMEによると、SDK自体にruntime dependenciesはありません。

## 実行条件

- Node.js 22.13以降、ESMプロジェクト、SpaceXSI API keyが必要です。READMEはAPIキーをサーバー側に置くよう案内し、ブラウザーとWorkerでの利用は既定でブロックすると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ESMプロジェクトで `npm install @grok/sdk` または `pnpm add @grok/sdk` を実行します。2. `XAI_API_KEY`（または `GROK_API_KEY`）を環境変数に設定します。3. `import { Grok } from "@grok/sdk"` でクライアントを作り、`client.responses.create({ model: "grok-4.7", input: "..." })` を呼び出します。READMEのquickstartに記載された手順です。

## 変更履歴

- 2026-12-28: 初回登録
