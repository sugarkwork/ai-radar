---
name: "LLM Wiki"
genre: "rag"
url: "https://github.com/nashsu/llm_wiki"
flags: ["unverified"]
risk_notes: "ライセンス条件は取得済み資料では確認できない。具体的なインストールコマンドと対応OSの内訳は添付READMEの取得範囲では不明。unverified。実用性・再現性は未確認。生成内容は原資料との照合が必要。 GitHub APIでライセンスを確認できていません。"
repo: "nashsu/llm_wiki"
stars: 22412
forks: 2523
open_issues: 310
size_kb: 40378
language: "TypeScript"
created: "2026-04-08"
updated: "2026-10-21"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 32
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2122869146941825247"]
fetched_at: "2026-12-23T09:43:51.868423+00:00"
---

# LLM Wiki

## 出来ること

- PDF、Office文書、画像、Webページなどを取り込み、出典付きWikiを段階的に生成する。Louvain法によるページのクラスタリング、任意のベクトル検索、Chrome拡張による収集、Obsidianでの閲覧をREADMEが説明している。

## 目的・背景

- KarpathyのLLM Wiki構想をデスクトップアプリとして実装したもの。原資料、生成Wiki、構造ルールを分け、取り込み時に知識を整理して継続的に更新する。

## 依存関係

- モデル設定をプロジェクトごとに管理し、ChatとIngestを別々に設定できる。任意のベクトル検索にはLanceDBとOpenAI互換エンドポイントを使用する。Deep Researchの検索先としてTavily、SerpApi、SearXNGが挙げられている。

## 実行条件

- クロスプラットフォームのデスクトップアプリ。利用するモデルとプロバイダーの設定が必要。ローカルHTTP APIは127.0.0.1:19828。PDF処理には内蔵・クラウド・ローカルMinerUの選択肢がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトを用意し、用途に合うテンプレートとモデルを設定する。
2. 文書やフォルダーを取り込む。WebページはChrome Web Clipperから収集できる。
3. 取り込み状況をActivity Panelで確認する。
4. Chatで質問し、必要に応じてRead Sources Onlyを使う。
5. Graphで関連ページを確認し、重要な回答は出典へ戻って照合する。

## 変更履歴

- 2026-12-23: 初回登録
