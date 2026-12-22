---
name: "Steel Browser"
genre: "agent-framework"
url: "https://github.com/steel-dev/steel-browser"
repo: "steel-dev/steel-browser"
license: "Apache-2.0"
stars: 8133
language: "TypeScript"
created: "2024-11-01"
updated: "2026-12-19"
forks: 1038
open_issues: 107
commits_30d: 27
commit_cadence: "daily"
commits_90d: 72
size_kb: 203041
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、ローカル起動時のポート3000と9223には認証がありません。信頼できないネットワークへ公開しないよう注意が記載されています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:26:31.950794+00:00"
---

# Steel Browser

## 出来ること

- 公式READMEは、SteelをAIアプリやエージェントがWebを操作するためのオープンソースブラウザーAPIと説明しています。PuppeteerとCDPを使ったブラウザー制御、Playwright・Seleniumからの接続、セッションやCookie・ローカルストレージの管理、プロキシ、Chrome拡張、ログ・セッション表示、ページのMarkdown化・スクリーンショット・PDF化などを機能として挙げています。これらはREADMEに記載された配布者の説明で、独立した性能・効果の検証結果ではありません。

## 目的・背景

- READMEは、Webエージェントやブラウザー自動化の基盤を自前で構築する代わりにSteelを使い、AIアプリケーションの開発に集中できることを目的として説明しています。

## 依存関係

- READMEによると、Node.jsでサーバーとUIを直接起動する方法ではNode.jsとChromeが必要です。Docker起動方法も掲載されています。

## 実行条件

- README記載のDocker起動例は `docker run -p 3000:3000 -p 9223:9223 ghcr.io/steel-dev/steel-browser` です。Mac SiliconでDocker Composeを使う場合は `DOCKER_DEFAULT_PLATFORM=linux/arm64 docker compose up` とする案内があります。Node.jsで直接起動する場合は `npm install` の後に `npm run dev` を実行し、Chrome実行ファイルをREADME記載のLinux・macOS・Windowsのパスに置くか、`CHROME_EXECUTABLE_PATH` で指定します。Docker起動時のポート3000と9223には認証がないため、READMEは公開インターネットや信頼できないネットワークへ公開しないよう警告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルDocker起動の最短例は、公式README記載の `docker run -p 3000:3000 -p 9223:9223 ghcr.io/steel-dev/steel-browser` です。ポート3000と9223は認証なしとの注意がREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
