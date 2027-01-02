---
name: "FlareSolverr"
genre: "agent-framework"
url: "https://github.com/FlareSolverr/FlareSolverr"
repo: "FlareSolverr/FlareSolverr"
license: "MIT"
stars: 16675
language: "Python"
created: "2020-06-09"
updated: "2026-10-24"
forks: 1348
open_issues: 127
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 1358
archived: false
flags: ["unverified"]
risk_notes: "投稿者による実際の検証効果は場面により異なるとの説明で、独立した動作確認は未実施です。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:47:37.638776+00:00"
---

# FlareSolverr

## 出来ること

- READMEでは、CloudflareおよびDDoS-GUARDの保護を通過するためのプロキシサーバーと説明されています。リクエストを受けるとSeleniumとundetected-chromedriverでChromeを起動し、チャレンジの解決またはタイムアウトを待ち、HTMLとCookieを返します。Cookieは他のHTTPクライアントで利用できるとされています。実際の成功率は投稿者が場面により異なると述べています。

## 目的・背景

- READMEの説明では、ブラウザーを使って対象URLを開き、Cloudflareチャレンジの解決を待ってHTMLとCookieを返すプロキシサーバーです。投稿者はAI Agentやブラウザー自動化での利用候補として紹介しています。

## 依存関係

- README記載の主な依存関係はSelenium、undetected-chromedriver、Chromeです。ソースから導入する場合はPython 3.11が必要で、LinuxではXvfb、macOSではXQuartzも必要とされています。Docker導入ではブラウザーを含むイメージの利用が推奨されています。

## 実行条件

- READMEによると、Dockerイメージはx86、x86-64、ARM32、ARM64に対応します。事前ビルド版とソース導入はx64のみです。Windows x64向けの事前ビルド版が案内されています。ブラウザー起動ごとにメモリを使うため、同時リクエスト数に注意し、インターネットへ公開しないようREADMEが警告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例では、`docker run -d --name=flaresolverr -p 127.0.0.1:8191:8191 -e LOG_LEVEL=info --restart unless-stopped ghcr.io/flaresolverr/flaresolverr:latest` で起動します。API利用例は`request.get`コマンドを含むJSONをHTTP POSTで送る形式です。READMEは外部からのインターネット公開を避けるよう警告しています。

## 変更履歴

- 2027-01-02: 初回登録
