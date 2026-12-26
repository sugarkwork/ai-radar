---
name: "Eye Data"
genre: "agent-framework"
url: "https://github.com/brightdata/social-listening-agent"
repo: "brightdata/social-listening-agent"
license: "unknown"
stars: 18
language: "TypeScript"
created: "2026-04-23"
updated: "2026-04-26"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 389
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:44:10.295883+00:00"
---

# Eye Data

## 出来ること

- READMEによると、トピックを指定してReddit、X、LinkedIn、公開ウェブ上の会話を発見し、投稿の感情・テーマ・リスク・機会を分析して、ナラティブと検索可能なグラフ・タイムラインにまとめる参照アプリ。READMEは約30秒、約90件の投稿を処理すると説明しているが、これは独立実測ではなくREADME上の説明。

## 目的・背景

- Bright Dataのウェブデータ基盤、NVIDIA NeMo Agent Toolkit、LLMパイプラインを組み合わせたソーシャルインテリジェンスの参照アプリ。READMEはソーシャルリスニング、ブランド・競合・市場調査の用途を挙げている。

## 依存関係

- README記載の構成要素はBright Data SERP API、Web Unlocker、NVIDIA NeMo Agent Toolkit、LangGraph、LLM、Neon Postgres。LLMはOpenRouter、NVIDIA NIM、ローカル推論など、OpenAI API互換のものを利用できるとの説明。

## 実行条件

- READMEのアーキテクチャ図にはNext.js 16、React 19、Tailwind、AWS Lightsail Container Service、Neon Postgresなどが記載されている。セルフホストに必要な認証情報、料金、具体的な導入条件は、提供されたREADME部分から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された処理の流れは、トピックからLLMが検索語を生成し、Bright Data SERP APIで検索、結果を収集・順位付けし、LLMで投稿を分析・統合して、グラフやタイムライン等を生成しNeon Postgresへ保存するもの。セルフホストの具体的なコマンドや設定手順は、提供されたREADME部分から確認できない。

## 変更履歴

- 2026-12-26: 初回登録
