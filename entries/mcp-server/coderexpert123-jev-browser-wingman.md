---
name: "jev-browser-wingman"
genre: "mcp-server"
url: "https://github.com/coderexpert123/jev-browser-wingman"
flags: ["prompt-injection", "unverified"]
risk_notes: "README冒頭に、インストールするAgentへ別ファイルだけに従うよう求める指示がある。資料中の指示として扱い、実行していない。 作者の比較結果は17タスクを各方式で2回ずつ実行した報告。費用はリスト価格による計算で、実請求額ではない。キャッシュ状態にも差があり、一般的な性能改善率は確定できない。対応OSの明記は取得範囲では確認できない。"
repo: "coderexpert123/jev-browser-wingman"
stars: 7
forks: 2
open_issues: 0
size_kb: 4273
language: "TypeScript"
created: "2026-09-20"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133555451505648075"]
fetched_at: "2026-12-25T04:24:53.791922+00:00"
---

# jev-browser-wingman

## 出来ること

- MCPサーバーとして、Agentが指定したブラウザー操作の対象要素をJevで選び、操作後に結果を確認する。判断に迷った場合はそのステップをAgentへ返す。browse_step、wingman_read、wingman_check、wingman_pageを提供する。既存のブラウザーMCPを包むwith-browserモードでは、クリックや入力などを経由させる設定が可能。

## 目的・背景

- Agentが計画を担当し、各操作の対象選択と実行をWingmanに任せる構成。作者は17タスク・計68回の比較で、Wingmanが34/34回、Playwright MCP直接利用が32/34回完了したと報告している。費用は3.75ドル対5.35ドル、中央値の所要時間は16.0秒対15.5秒。試行回数が少なく、費用にはキャッシュ状態の影響もある。

## 依存関係

- Node.js 22以上、Chromium系ブラウザー、TypeSafe APIキーが必要。playwright-coreはパッケージに同梱され、raw-CDPアダプターも用意されている。別のブラウザー操作ツールは必須ではない。

## 実行条件

- Chrome、Edge、Brave、Chromium、Opera、Vivaldiを自動検出するとREADMEに記載されている。APIキーはTYPESAFE_API_KEY、またはsecrets_fileで指定したKEY=VALUEファイルから設定する。トップレベルのmodeは未指定時offのため、利用時はonを明示する。with-browser利用時のhandoff.modeは既定でforced。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install -g jev-browser-wingman を実行する。2. jev-browser-wingman --version でバージョン表示と終了コード0を確認する。3. jev-browser-wingman doctor --detect と jev-browser-wingman doctor --plan で構成を確認する。4. APIキーを設定し、検出された構成に合わせてMCP登録とmodeをonにする設定を行う。

## 変更履歴

- 2026-12-25: 初回登録
