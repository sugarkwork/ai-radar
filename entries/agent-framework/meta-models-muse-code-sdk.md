---
name: "Muse Code SDK"
genre: "agent-framework"
url: "https://github.com/meta-models/muse-code-sdk"
repo: "meta-models/muse-code-sdk"
stars: 111
forks: 21
open_issues: 121
size_kb: 913575
language: "TypeScript"
created: "2026-08-28"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 51
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138968494947668467"]
fetched_at: "2027-01-01T21:46:09.696777+00:00"
---

# Muse Code SDK

## 出来ること

- Muse Session Protocol（MSP）を通じてMuse Codeのエージェントセッションを操作するクライアントを、TypeScriptで構築するためのSDK。READMEにはSDKリファレンス、プロトコル仕様、ガイド、cookbookが案内されています。

## 目的・背景

- Muse Code向けのクライアント開発に使うSDKと開発者向けドキュメントを提供します。公開ドキュメントはDeveloper Previewと明記されています。

## 依存関係

- npmから`@muse-code/sdk`をインストールできます。READMEによると実行時依存関係はありません。ソースからのビルドにはNode.js 20以上が必要です。

## 実行条件

- SDKのバージョンはMuse Codeと同じX.Y.Zで対応します。READMEは正確なバージョンの固定と、更新前のchangelog確認を勧めています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で`npm install @muse-code/sdk`を実行し、README記載のquickstartを参照してください。ソースから試す場合はリポジトリのルートで`npm install`、`npm run build`、`npm test`を実行します。READMEによると、実際の`muse`ホストバイナリを起動する2つのテストは、そのバイナリがない単独checkoutでは失敗します。

## 変更履歴

- 2027-01-01: 初回登録
