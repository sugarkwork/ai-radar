---
name: "AssppWeb"
genre: "link-service"
url: "https://github.com/Lakr233/AssppWeb"
repo: "Lakr233/AssppWeb"
license: "MIT"
stars: 4145
language: "TypeScript"
created: "2026-02-08"
updated: "2026-10-20"
forks: 715
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 2079
archived: true
flags: ["unverified"]
risk_notes: "公開インスタンスに公式提供はなく、改変されたフロントエンドが認証情報を取得する危険があるとREADMEが明記している。利用するインスタンスの信頼性、IPA取得・インストールの実用性、各アプリでの動作は独立確認していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/ruyi3699/status/2121122890162544720"]
fetched_at: "2026-12-10T04:25:14.519156+00:00"
---

# AssppWeb

## 出来ること

- READMEは、Apple IDで認証してアプリを検索し、ライセンスを取得し、IPAをiOS端末へ直接インストールするWebツールと説明している。READMEによれば、AppleとのAPI通信はブラウザー内で行い、サーバーはWispプロトコルのTCPリレーと公開CDNからのIPAコンパイルを担う。これらはREADMEの機能説明であり、独立した動作確認ではない。

## 目的・背景

- App Store外からiOSアプリを取得・インストールするためのWebツールとしてREADMEに記載されている。投稿者はApp Storeの審査を経ずにインストールできる趣旨を述べているが、その主張の実用性や対象アプリごとの条件は独立確認していない。

## 依存関係

- READMEの説明では、Apple API通信にブラウザー内のWebAssembly（libcurl.js、Mbed TLS 1.3）を使用し、サーバーとの通信にWebSocket上のWispプロトコルを使用する。Docker Composeによるセルフホスト手順も掲載されている。

## 実行条件

- セルフホストにはDocker Composeが必要。iOSへのインストールリンクには有効なTLS証明書を使うHTTPSリバースプロキシが必要で、プロキシまたはCDNでWebSocket接続を許可する必要があるとREADMEに記載されている。CloudflareへのデプロイにはWorkers Paidプランが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker Compose手順では、`curl -O https://raw.githubusercontent.com/Lakr233/AssppWeb/main/compose.yml`でcompose.ymlを取得し、`docker compose up -d`を実行する。iOSへのインストールにはHTTPSリバースプロキシとWebSocket接続の設定も必要。READMEは公開インスタンスの利用に注意を促し、信頼できるインスタンスか自前のホストを使うことを推奨している。

## 変更履歴

- 2026-12-10: 初回登録
