---
name: "RustCrawl"
genre: "rag"
url: "https://github.com/RustXNG/RustCrawl"
repo: "RustXNG/RustCrawl"
license: "AGPL-3.0"
stars: 23
language: "Rust"
created: "2026-12-24"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 1308
archived: false
flags: ["unverified"]
risk_notes: "投稿の「0.28秒で218ページ」「Firecrawlより速い・軽い・高性能」という比較は、添付READMEだけでは同じ条件の測定として確認できない。READMEのベンチマーク画像説明には64 KiB HTMLの処理速度としてRustCrawl 4,903 pages/sec、Firecrawl公式画像 27〜103 pages/secとあるが、測定条件の詳細は提示された本文から確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sahenjpn/status/2137056292938318168"]
fetched_at: "2026-12-27T15:29:10.504465+00:00"
---

# RustCrawl

## 出来ること

- 単一URLの取得とMarkdown・テキスト・HTML抽出、複数URLのバッチ処理、サイトクロール、サイト内URLの発見、ページ変更の差分確認を提供するとREADMEに記載。HTTP APIとMCPの両方から利用でき、Firecrawlの`/v1/*`互換エンドポイントも説明されている。

## 目的・背景

- Webページの本文を抽出してAIに渡す用途を想定したRust製クローラー。静的ページではRedis、Node.js、ヘッドレスブラウザーを必須としないとREADMEに記載されている。

## 依存関係

- READMEのcrates.ioインストール条件はRust 1.89以上。Linux x86_64/aarch64およびApple siliconではclangが必要とされ、その他のターゲットまたは`--no-default-features`では純Rustのフォールバックを使うと記載。PDF抽出には`pdftotext`、SPA再描画には任意のNode/Playwright環境、検索にはRustXNGが必要となる場合がある。

## 実行条件

- README記載の基本手順は`cargo install rustcrawl --locked`の後に`rustcrawl serve`。ソースからは`cargo build --release --locked`。Docker実行例もある。静的ページの処理にヘッドレスブラウザーは不要とされる一方、`actions`、`waitFor`、`screenshot`にはヘッドレスブラウザーが必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cargo install rustcrawl --locked`でインストール。2. `rustcrawl serve`で起動。3. READMEの例では`POST /fetch`にJSONでURLと`mode: "markdown"`を渡して本文を取得する。

## 変更履歴

- 2026-12-27: 初回登録
