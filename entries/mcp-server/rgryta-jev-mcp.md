---
name: "jev-mcp"
genre: "mcp-server"
url: "https://github.com/rgryta/jev-mcp"
repo: "rgryta/jev-mcp"
license: "unknown"
stars: 1
language: "Rust"
created: "2026-11-12"
updated: "2026-12-24"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 50
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスは不明でした。READMEにもライセンスの記載がなく、利用条件は確認できていません。応答時間と費用の記述はREADME上の作者の説明で、独立した測定結果ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123770926877552734"]
fetched_at: "2026-12-26T02:30:10.237715+00:00"
---

# jev-mcp

## 出来ること

- Jevモデルに対し、yes/no確率を返す質問、定義した選択肢から選ぶ質問、基準に沿ったスコア付けを行えます。複数候補に同じyes/no質問を行い、確率順に並べるrank機能もあります。READMEはJevが文章を生成せず、送信された内容について型付きの回答を返すと説明しています。

## 目的・背景

- エージェントが多数の項目を仕分けし、詳しく読む候補を絞る用途をREADMEで紹介しています。READMEには応答時間約150ミリ秒、費用は1回あたり1セント未満との作者説明がありますが、独立測定の根拠は確認していません。

## 依存関係

- README記載の設定ではTypesafe APIキー（TYPESAFE_API_KEY）が必須です。開発手順にはRustのcargoを使用します。

## 実行条件

- MCPサーバーはstreamable HTTPで提供され、既定のホストは0.0.0.0、ポートは8000です。READMEにはDocker Composeの例と、scratchベースの静的バイナリイメージが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Typesafe APIキーを用意し、TYPESAFE_API_KEYを設定します。必要に応じてJEV_MODELでモデル版を固定し、JEV_MCP_ALLOWED_HOSTSをMCPクライアントが使うホスト名に合わせてから起動します。README記載のエンドポイントは/mcpと/healthzです。

## 変更履歴

- 2026-12-26: 初回登録
