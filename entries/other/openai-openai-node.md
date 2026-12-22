---
name: "OpenAI TypeScript and JavaScript API Library"
genre: "other"
url: "https://github.com/openai/openai-node"
repo: "openai/openai-node"
license: "Apache-2.0"
stars: 11325
language: "TypeScript"
created: "2021-12-14"
updated: "2026-12-20"
forks: 1644
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 30828
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134559931152163048"]
fetched_at: "2026-12-21T07:07:09.566064+00:00"
---

# OpenAI TypeScript and JavaScript API Library

## 出来ること

- READMEによると、TypeScript・JavaScriptからOpenAI REST APIを利用できる。Responses APIでの文章生成、画像分析、会話の継続、ツール結果の送信に対応する。

## 目的・背景

- OpenAPI仕様から生成されたSDKで、REST APIへのアクセスを簡便にする。手動で会話履歴を管理する場合、出力項目の順序を保持する必要がある。メッセージだけに絞ると推論やツール呼び出しの項目が失われ、次のリクエストが失敗する場合がある。

## 依存関係

- npmパッケージは openai。X.509認証の統合にはオプションの undici peer が必要。

## 実行条件

- READMEにはnpmとDenoの導入方法がある。通常のAPIキー認証では OPENAI_API_KEY を利用できる。ワークロードID認証は apiKey と排他的。X.509認証はNode.js専用で、README記載の対応先は https://mtls.api.openai.com/v1 に限定される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install openai` を実行する。
2. `OPENAI_API_KEY` を環境変数に設定する。
3. 利用可能なモデルIDを指定して以下を実行する。
```ts
import OpenAI from 'openai';
const client = new OpenAI();
const response = await client.responses.create({
  model: 'YOUR_MODEL_ID',
  input: 'Hello!'
});
console.log(response.output_text);
```
手順はREADMEに基づく。API呼び出しは未実施。

## 変更履歴

- 2026-12-22: 初回登録
