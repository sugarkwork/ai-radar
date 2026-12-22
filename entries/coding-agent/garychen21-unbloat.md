---
name: "Unbloat"
genre: "coding-agent"
url: "https://github.com/GaryChen21/unbloat"
repo: "GaryChen21/unbloat"
license: "MIT"
stars: 10
language: "Python"
created: "2026-12-18"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 2718
archived: false
flags: ["unverified"]
risk_notes: "README記載のトークン削減率・正答率・費用削減率は作者側の報告で、独立した実測として確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135154760202486126"]
fetched_at: "2026-12-22T03:57:31.000298+00:00"
---

# Unbloat

## 出来ること

- ログ・ファイル・ツール出力を短い行番号付きダイジェストに折りたたみ、原文はローカルの保管領域に保持して、必要な行を取得する仕組みを提供します。READMEではAgent Skill、MCPサーバー、stdioプロキシ、HTTP APIプロキシ、CLI、エージェント用フックを案内しています。

## 目的・背景

- 大きな入力を会話の各ターンで繰り返し送る場面に対し、原文を失わずに参照用の短い表示へまとめることを目的としています。READMEは、圧縮前に5分間のPrompt Cacheの損益分岐点を計算すると説明しています。トークン削減率や正答率などの数値はREADMEに記載された作者側の報告です。

## 依存関係

- READMEによると必須依存関係はありません。`unbloat[exact]`を導入すると、OpenAIの`o200k_base`による正確なトークン計数を追加できます。

## 実行条件

- READMEのバッジにはPython 3.10+とあります。MCP対応エージェントやOpenAI／Anthropic互換エンドポイントでの利用例を記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install unbloat`でインストールします。過去セッションの監査は`unbloat audit`、ファイルの折りたたみは`unbloat fold worker.log --focus "deadlock|saturat"`で実行する例があります。MCPサーバーのプロキシ例は`unbloat proxy --label github -- npx -y @modelcontextprotocol/server-github`です。

## 変更履歴

- 2026-12-22: 初回登録
