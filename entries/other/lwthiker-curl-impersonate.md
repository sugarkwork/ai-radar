---
name: "curl-impersonate"
genre: "other"
url: "https://github.com/lwthiker/curl-impersonate"
repo: "lwthiker/curl-impersonate"
license: "MIT"
stars: 7325
language: "Python"
created: "2022-02-17"
updated: "2024-07-18"
forks: 630
open_issues: 83
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 539
archived: false
flags: ["unverified"]
risk_notes: "READMEは対応ブラウザーをChrome 99〜117、Edge 99〜101、Firefox 91 ESR〜117、Safari 15.3/15.5として記載しています。これはREADME記載の対象版であり、現在のブラウザーとの一致や実用上の回避効果を独立に確認したものではありません。README上の最終更新日は2024-07-18で、直近90日のコミットは0件です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2126058664234450974"]
fetched_at: "2027-01-01T03:10:33.815714+00:00"
---

# curl-impersonate

## 出来ること

- curlをベースにした特別ビルドで、README記載のChrome、Edge、Safari、Firefoxの各対象版に似せたTLSおよびHTTPハンドシェイクを行うと説明されています。コマンドラインツールとして、また通常のlibcurlの代わりに組み込むライブラリとして利用できます。

## 目的・背景

- READMEは、TLSやHTTP/2のハンドシェイクの差異を使ってHTTPクライアントを識別するフィンガープリンティングを背景として挙げています。ブラウザーの通信特性に近づけるため、curlのビルドやTLS設定、HTTP/2設定などを変更したと説明しています。

## 依存関係

- README記載のプリコンパイル済みバイナリを使う場合、NSSとCA証明書が必要で、zlibも必要とされています。Chrome系ビルドにはBoringSSL、Firefox系ビルドにはNSSを使うとREADMEにあります。

## 実行条件

- READMEはLinuxおよびIntel搭載macOS向けのプリコンパイル済みバイナリを案内しています。対応ブラウザー版はREADMEの表に記載された版に限られます。ほかのOSや現在のブラウザー版への対応状況は、添付READMEからは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、対応するラッパースクリプトを使い `curl_chrome116 https://www.wikipedia.org` と実行します。追加のコマンドライン引数も渡せますが、TLSシグネチャが変わり検出される可能性があるとREADMEは注意しています。

## 変更履歴

- 2027-01-01: 初回登録
