---
name: "AiToEarn"
genre: "agent-framework"
url: "https://github.com/yikart/AiToEarn"
repo: "yikart/AiToEarn"
license: "MIT"
stars: 29582
language: "TypeScript"
created: "2025-02-24"
updated: "2026-12-14"
forks: 5119
open_issues: 4
commits_30d: 31
commit_cadence: "daily"
commits_90d: 74
size_kb: 377622
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるオフラインの店舗紹介による成果報酬や、実際の収益・効果はREADMEで確認できず、実用性も独立検証していない。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/Huahuazo/status/2132771143945794021"]
fetched_at: "2026-12-17T02:52:16.504028+00:00"
---

# AiToEarn

## 出来ること

- 公式READMEでは、AiToEarnをコンテンツの収益化・配信・交流・作成を支援するAIエージェント基盤として説明している。配信先として中国国内・海外の複数プラットフォームを列挙し、14以上のプラットフォームへの一括配信とカレンダーによる予約を案内。ブラウザー拡張による自動いいね・保存・フォロー、AIコメント返信、購入意向の検出、動画生成モデルの呼び出し・翻訳・編集、画像生成、複数コンテンツの並行作成も説明している。これらはREADMEに記載された機能で、独立した動作検証や成果の確認はしていない。

## 目的・背景

- 一人会社、クリエイター、ブランド、企業が、コンテンツを作成・配信・収益化する作業をAIエージェントで支援することを目的としてREADMEに記載。収益化方式として、商業タスクを販売し、成果に応じてCPS・CPE・CPMで精算する仕組みを説明している。投稿にあるオフライン店舗紹介による報酬や、収益が実際に得られることはREADMEから確認できない。

## 依存関係

- READMEにはNode 20.18.xのバッジがある。MCP連携には対応するAIアシスタント、API Keyの取得、API Keyの環境に合った接続先が必要と記載。ブラウザー拡張やDocker展開など、機能別の詳細な依存関係は添付READMEの記載範囲では確認できない。

## 実行条件

- READMEは、Webサイトをブラウザーから使う方法、MCP対応AIアシスタントから接続する方法、サーバーにDocker展開する方法を案内している。MCP連携では設定からAPI Keyを作成し、キーの発行元に応じて中国版または国際版のMCP/SSE URLを選ぶ。環境とキーが一致しないと401になる旨も記載。実際の接続・実行は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMCP連携手順：1) AiToEarnの設定でAPI Keyを作成する。2) 利用するAIアシスタントのMCP設定に、キーの環境に合う接続先を追加する。中国版は https://aitoearn.cn/api/unified/mcp、国際版は https://aitoearn.ai/api/unified/mcp。3) API Keyの環境と接続先が一致していることを確認する。認証や実行は検証していない。

## 変更履歴

- 2026-12-17: 初回登録
