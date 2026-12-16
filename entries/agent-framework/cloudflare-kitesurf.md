---
name: "Kitesurf"
genre: "agent-framework"
url: "https://github.com/cloudflare/kitesurf"
repo: "cloudflare/kitesurf"
license: "Apache-2.0"
stars: 2883
language: "TypeScript"
created: "2026-09-30"
updated: "2026-12-16"
forks: 183
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 56702
archived: false
flags: ["unverified"]
risk_notes: "Cloudflare上での実行にはWorkers PaidプランのDynamic Workersが必要。ローカル実行やDockerイメージは認証を備えず、READMEは未信頼サイトを開かないよう警告している。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Ryrenz/status/2121770540473946474"]
fetched_at: "2026-12-16T19:40:33.730780+00:00"
---

# Kitesurf

## 出来ること

- Cloudflare公式READMEによると、KitesurfはCloudflare Workers上で動く実験的なブラウザーエンジンです。HTMLを解析し、CSSを適用し、ページJavaScriptを実行してスクリーンショットを生成します。Chromeやブラウザーコンテナを使わず、Chrome DevTools Protocol（CDP）に対応し、PuppeteerなどのCDPクライアントから接続できます。

## 目的・背景

- READMEは、Chromeやブラウザーコンテナなしでブラウザー処理をWorkers上で動かすエンジンとして説明しています。投稿者は、エージェントがブラウザーを使う際のリソース負担や拡張の難しさを背景として述べています。

## 依存関係

- ローカル開発ではBazelisk（bazelとして使用）、Node.js 22以上、pnpm 9.15.4が必要です。macOSではGNU tar、Linuxではlibstdc++開発ファイルを含むGCCが必要です。RustはREADMEによると、vendored crateのパッチを編集する場合に限って必要です。Dockerイメージを使う場合、ホストにBazel・Node.js・Rustは不要です。

## 実行条件

- Cloudflare上で実行するにはWorkers PaidプランとDynamic Workersが必要です。ローカル開発は`wrangler dev`を使います。READMEは、ローカルのworkerdは強化されたサンドボックスではないため未信頼サイトを開かないこと、エンジンには認証がなく公開ネットワークにポートを公開しないことを警告しています。DockerイメージはCloudflareアカウントなしで起動できますが、同じく未信頼サイトを開かないようREADMEが警告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルでは、READMEの手順に従いリポジトリをcloneし、`pnpm install --frozen-lockfile`を実行してから`pnpm run dev`を起動します。Dockerでは`docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf`で起動できます。Puppeteerからは`puppeteer-core`を導入し、`browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser"`に接続してページを開き、スクリーンショットを取得する例がREADMEにあります。

## 変更履歴

- 2026-12-16: 初回登録
