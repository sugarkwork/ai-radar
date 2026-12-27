---
name: "Solana Pay Kit"
genre: "mcp-server"
url: "https://github.com/solana-foundation/pay-kit"
repo: "solana-foundation/pay-kit"
license: "MIT"
stars: 82
language: "Rust"
created: "2026-03-18"
updated: "2026-12-24"
forks: 49
open_issues: 88
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 34
size_kb: 68770
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/JarvissRadar/status/2131313242773360699"]
fetched_at: "2026-12-27T19:36:22.159154+00:00"
---

# Solana Pay Kit

## 出来ること

- HTTPサーバーが`402 Payment Required`と決済チャレンジを返し、クライアントが支払い後に同じリクエストを支払い証明付きで再送する仕組みを提供します。READMEによると、x402は単一の受取先向け、MPPは複数受取先への分配やサーバー側の手数料計算、別の手数料支払者に対応します。サーバーSDKはTypeScript、Rust、Go、Python、Ruby、PHP、Lua、クライアントSDKはTypeScript、Rust、Go、Python、Kotlin、Swiftに対応すると記載されています。

## 目的・背景

- API、SaaS、AgentなどがHTTP経由で提供する機能に、ステーブルコイン決済を組み込むためのツールキットです。READMEは、決済後に同一リクエストを再送する共通の流れでx402とMPPを扱えると説明しています。

## 依存関係

- READMEのRubyクイックスタート例では`sinatra/base`と`solana_pay_kit`を読み込みます。言語ごとの具体的な依存関係は各言語ディレクトリのREADMEを参照するよう案内されています。

## 実行条件

- READMEのRuby例は`config.ru`として保存し、`bundle exec rackup`で起動する手順です。Playgroundは`playground/`で`pnpm install`後に`pnpm dev`を実行し、ローカルサーバーを起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rubyの例では、Sinatraアプリに`require_payment! usd("0.10")`を置いた`/report`エンドポイントを定義し、`config.ru`として保存して`bundle exec rackup`で起動します。未払いのHTTPリクエストには402が返り、README記載の`pay curl`経由では支払い後にリクエストが再送されます。

## 変更履歴

- 2026-12-27: 初回登録
