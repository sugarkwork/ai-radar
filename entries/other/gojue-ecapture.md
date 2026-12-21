---
name: "eCapture"
genre: "other"
url: "https://github.com/gojue/ecapture"
repo: "gojue/ecapture"
stars: 15640
forks: 1672
open_issues: 13
size_kb: 18370
language: "C"
created: "2022-03-13"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 38
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134715253376319891"]
fetched_at: "2026-12-21T06:20:58.181848+00:00"
---

# eCapture

## 出来ること

- eBPFを利用したTLS平文の取得、Go TLSの通信取得、Bash・Zshの入力コマンド取得、MySQL・MariaDBのクエリ監査を提供する。Linux版にはPostgreSQLのsimple query取得など計8モジュールがある。

## 目的・背景

- READMEによれば、MITMプロキシや独自CAのインストールを使わずにTLS通信を調査できる。取得対象のライブラリや実行ファイル、取得権限に依存する。

## 依存関係

- TLS取得では対象に応じてOpenSSL、BoringSSL、GnuTLS、Go TLSなどを使用する。GoTLSでは対象バイナリを --elfpath で指定する。

## 実行条件

- Linux x86_64はカーネル4.18以降、aarch64は5.5以降、LoongArch64は6.6以降。Androidはx86_64とaarch64に対応。取得にはroot権限または特定のLinux capabilitiesが必要。WindowsとmacOSは非対応。Docker実行時の --privileged=true はホストへの広範なアクセスを許可するため、READMEは本番環境で個別のcapabilitiesを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesから対象環境のELFバイナリを取得・展開し、`ecapture --help` で確認する。許可されたLinux環境で `sudo ecapture tls` を実行し、OpenSSLにリンクされたクライアントからHTTPSリクエストを生成する。必要に応じて `-i` でインターフェースを指定する。READMEではループバックに `-i lo` を案内している。

## 変更履歴

- 2026-12-21: 初回登録
