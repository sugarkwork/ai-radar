---
name: "AI Connect"
genre: "agent-framework"
url: "https://github.com/tensorpass/aiconnect"
repo: "tensorpass/aiconnect"
license: "Apache-2.0"
stars: 1010
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-26"
forks: 495
open_issues: 386
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3567
archived: false
flags: ["unverified"]
risk_notes: "サイト側の費用や訪問者向け無料回答数などの記述はREADME上の説明。実際の利用条件や適用範囲は、導入前に公式サービスの現行案内で確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2124512395112718584"]
fetched_at: "2026-12-27T02:57:50.293877+00:00"
---

# AI Connect

## 出来ること

- WebサイトにAIチャットを組み込み、訪問者が接続したChatGPT、Claude、Gemini、Grok、OpenRouterのアカウントやAPIキーなどを使って回答させるSDK。READMEにはWeb Components、React、Next.js、Vue、Svelte、WordPress、Shopify向けの導入案内が記載されている。サイト独自のデータを参照させる場合はMCPサーバーのアドレスを設定する。

## 目的・背景

- READMEでは、訪問者自身のAIアカウントでWebサイトのAI機能を動かし、サイトがプロバイダーのキーを保持せず回答ごとの推論費用も負担しない仕組みとして説明されている。これは作者による説明で、個別のサービス条件や実利用時の費用を独立に確認したものではない。

## 依存関係

- README記載の基本手順では、サイトキー作成コマンドの利用にNode.js（npx）が必要。Web Componentsの例ではnpmパッケージのスクリプトをjsDelivrから読み込む。サイト固有データを回答に使う設定では、別途MCPサーバーが必要。

## 実行条件

- WebサイトへSDKのスクリプトとチャット要素を追加し、サイトキーを設定する。キー作成はブラウザーでTensorPassにサインインする方法、アカウントMCPサーバーを使う方法、またはYour sitesページを使う方法がREADMEに記載されている。訪問者側はAI Wallet等にAIアカウントを接続する手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx @tensorpass/aiconnect site-key shop.example` を実行してサイトキーを作成する（Node.jsが必要。README記載のWebページから作成する方法もある）。
2. READMEの例のように、`@tensorpass/aiconnect-elements` のスクリプトと `<aiconnect-chat>` 要素をページに追加し、`data-site-key` にキーを設定する。
3. サイトデータを参照させる場合は、利用可能なMCPサーバーのアドレスを `mcp` に設定する。

## 変更履歴

- 2026-12-27: 初回登録
