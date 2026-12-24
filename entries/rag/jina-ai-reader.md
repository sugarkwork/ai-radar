---
name: "Reader"
genre: "rag"
url: "https://github.com/jina-ai/reader"
flags: ["unverified"]
risk_notes: "READMEはAPIの利用を無料と説明していますが、料金・レート制限の具体的な条件は添付範囲にありません。READMEは最新の既定値と検証ルールをライブAPI文書で確認するよう案内しています。"
repo: "jina-ai/reader"
stars: 12353
forks: 914
open_issues: 68
size_kb: 1767
language: "TypeScript"
created: "2024-04-10"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2135795824248721840"]
fetched_at: "2026-12-24T08:44:22.235160+00:00"
---

# Reader

## 出来ること

- 公式READMEによると、ReaderはURLをLLM向けの入力に変換するRead機能と、検索語でWebを検索して結果ページの内容を取得するSearch機能を提供します。Webページ、PDF、Word・Excel・PowerPoint文書、画像を扱うと説明されています。

## 目的・背景

- READMEは、ReaderをLLMやエージェント、RAGシステムに渡す入力を整えるサービスとして紹介しています。リポジトリはr.jina.aiとs.jina.aiのコードベースのオープンソース部分で、MongoDBを使うSaaSストレージ層は含まれないと説明されています。

## 依存関係

- 添付READMEの確認範囲では、利用時の依存関係を特定できません。

## 実行条件

- 添付READMEの確認範囲では、ローカル実行に必要なOS・バージョン・依存ソフトなどの条件を特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単一URL取得は、対象URLの前に「https://r.jina.ai/」を付けてアクセスします。Web検索は「https://s.jina.ai/」の後ろに検索語を付けます。コードから検索する場合は検索語をURLエンコードするようREADMEが案内しています。

## 変更履歴

- 2026-12-24: 初回登録
