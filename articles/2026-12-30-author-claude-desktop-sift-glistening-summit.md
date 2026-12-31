---
name: "Claude DesktopのSiftとGlistening Summitに関する調査報告"
genre: "article"
url: "https://x.com/gocacheme/status/2138095993614954539"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "投稿者の観察内容を独立に再現・検証した資料は確認できていない。特にGlistening Summitについては、コードの存在とデータ送信の実行を区別する必要がある。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/gocacheme/status/2138095993614954539"]
fetched_at: "2026-12-31T02:59:41.931376+00:00"
---

# Claude DesktopのSiftとGlistening Summitに関する調査報告

## テーマ

- Claude Desktop 20.3155.2で投稿者が調べたSiftとGlistening Summitに関する観察報告。

## 著者の主張

- 投稿者は、12月28日にMac上のClaude Desktopからs-cdn.anthropic.com宛ての77個の空でないクエリパラメータを含むリクエストを確認し、サーバーから1×1 GIFが返ったと述べる。また、Glistening SummitのコードをMac上で見つけたと報告し、WebGL・Canvas fingerprintingと一部が暗号化されたWebAssembly collectorに言及している。投稿者自身も、Glistening Summitがデータを送信中かどうかは確認できなかったとしている。

## 裏取り・注意点

- 投稿者の観察を独立に再現した証拠は確認できていない。Sulatの調査記事もSiftスクリプトのテストとGlistening Summitのコードについて別途報告しているが、投稿者のMacでの観察そのものを検証する資料ではない。コードの存在、機能に関する解析、実際の送信は区別して読む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元投稿（投稿者の報告）: https://x.com/gocacheme/status/2138095993614954539
関連する独立記事: Sulat, “Claude Desktop’s other two device checks: Sift explained” https://news.sulat.com/2026/12/30/claude-desktop-sift/

## 変更履歴

- 2026-12-31: 初回登録
