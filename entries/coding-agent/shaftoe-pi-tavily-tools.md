---
name: "Pi Tavily Web Search & Extract Extension"
genre: "coding-agent"
url: "https://github.com/shaftoe/pi-tavily-tools"
repo: "shaftoe/pi-tavily-tools"
license: "MIT"
flags: ["unverified"]
risk_notes: "Tavilyの無料枠（月1,000リクエスト、README記載）やプラン条件は変わる可能性があり、現行条件は未確認。"
stars: 10
forks: 2
open_issues: 8
size_kb: 600
language: "TypeScript"
created: "2026-04-05"
updated: "2026-12-22"
archived: false
commits_30d: 12
commits_90d: 31
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134182018527232490"]
fetched_at: "2026-12-22T12:26:42.239788+00:00"
---

# Pi Tavily Web Search & Extract Extension

## 出来ること

- READMEは、Pi coding agentにTavily APIを使った `web_search` と `web_extract` の2つのツールを追加すると説明している。検索は期間や検索深度、画像、raw contentを指定でき、抽出は複数URL（最大20件）、出力形式、画像、クエリによる絞り込みを指定できるとしている。これらはREADMEの説明であり、実用性・再現性は独立確認していない。

## 目的・背景

- READMEでは、最新情報や時間依存の情報を検索し、Webページの内容を分析用に抽出する拡張として紹介されている。

## 依存関係

- README記載の依存先はPi coding agentとTavily API。環境変数 `TAVILY_API_KEY` に有効なAPIキーを設定する必要がある。

## 実行条件

- READMEの例では、APIキーを環境変数として設定してPiを起動する。APIキーの取得にはTavilyのアカウント登録が必要とREADMEに記載されている。対応OSやその他の実行条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm導入手順は `pi install npm:@alexanderfortin/pi-tavily-tools`。その後、`export TAVILY_API_KEY="your-api-key-here"` でキーを設定し、Piから「Search for the latest version of React」などと依頼する。Gitからの導入例は `pi install git:github.com/shaftoe/pi-tavily-tools`。手順はREADMEを出典として掲載しており、実機での動作は未確認。

## 変更履歴

- 2026-12-22: 初回登録
