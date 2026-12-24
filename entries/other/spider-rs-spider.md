---
name: "Spider"
genre: "other"
url: "https://github.com/spider-rs/spider"
repo: "spider-rs/spider"
license: "MIT"
stars: 2904
language: "Rust"
created: "2018-01-07"
updated: "2026-12-20"
forks: 335
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 70
size_kb: 15171
archived: false
flags: ["unverified"]
risk_notes: "README記載の「Apple M1 Maxでloopback上の10万ページを3.9秒でクロール」は作者側のベンチマーク主張で、独立した再測定ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:20:37.542905+00:00"
---

# Spider

## 出来ること

- Webサイトを並行してクロールし、取得したページを順次受け取れる。通常はHTTPで取得し、`chrome`機能を有効にするとヘッドレスChromeでJavaScriptが必要なページを描画できる。ページ数・深さ・遅延・並行数・リトライなどの制限、robots.txt対応、キャッシュ、サイトマップ検出、WARC出力、複数ホストへの分散にも対応するとREADMEに記載されている。

## 目的・背景

- Rust向けのWebクローラー／スクレイパー。READMEは、単一マシンでのクロールから、独自ホストによる分散実行やSpider Cloud利用までを案内している。

## 依存関係

- Rustライブラリは`cargo add spider`で追加する。Chrome描画には`chrome`機能が必要。READMEには別途、CLI、Node.js、Python、MCPサーバー向けのパッケージ導入コマンドも記載されている。

## 実行条件

- Rustライブラリとして利用可能。JavaScript描画ではローカル側のChromeが必要とREADMEに記載。具体的なRustバージョンやOS要件は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`cargo add spider`で追加し、Rustコードで`Website::new("https://example.com")`を作成、`subscribe(0)`でページ受信を開始してから`crawl().await`を呼ぶ。取得ページのステータスコードとURLを出力する例が掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
