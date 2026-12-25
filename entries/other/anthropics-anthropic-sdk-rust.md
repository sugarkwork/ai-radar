---
name: "Anthropic SDK for Rust"
genre: "other"
url: "https://github.com/anthropics/anthropic-sdk-rust"
flags: ["unverified"]
risk_notes: "元投稿が述べる Managed Agents、ストリーミング、ツール呼び出しの対応は添付 README では確認できない。Public beta のため破壊的変更があり得る。"
repo: "anthropics/anthropic-sdk-rust"
stars: 247
forks: 30
open_issues: 24
size_kb: 7543
language: "Rust"
created: "2026-11-28"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 82
commits_90d: 82
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/HeLi8866/status/2133454390371737631"]
fetched_at: "2026-12-25T06:06:43.925020+00:00"
---

# Anthropic SDK for Rust

## 出来ること

- Rust アプリケーションから Claude API にアクセスできる。README では Tokio 上で Messages API を非同期に呼び出し、応答テキストを取得する例を掲載。型・メソッド・Cargo feature のリファレンスは docs.rs に案内されている。

## 目的・背景

- Anthropic が公式に開発・保守する SDK。crate の 0.1.0 以降は Anthropic が保守し、コミュニティ製の 0.0.x とは API が異なる。Public beta のため、今後コードの更新を要する破壊的変更があり得る。

## 依存関係

- README によると、デフォルト TLS ライブラリには C コンパイラ、デフォルト HTTP クライアントには Tokio ランタイムが必要。

## 実行条件

- Rust 1.94.1 以上。例では ANTHROPIC_API_KEY 環境変数から API キーを読み込む。Claude API の利用には Anthropic との契約条件が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust プロジェクトで `cargo add anthropic` を実行する。README の例に沿って Tokio の非同期 main を用意し、`Client::from_env()?` でクライアントを作成する。`client.messages().create(params).await?` でメッセージを作成し、`message.text()` で本文を取得する。

## 変更履歴

- 2026-12-25: 初回登録
