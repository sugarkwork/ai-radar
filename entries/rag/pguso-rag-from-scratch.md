---
name: "RAG from Scratch"
genre: "rag"
url: "https://github.com/pguso/rag-from-scratch"
repo: "pguso/rag-from-scratch"
license: "MIT"
stars: 1678
language: "JavaScript"
created: "2025-10-27"
updated: "2026-03-11"
forks: 200
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1329
archived: false
flags: ["unverified"]
risk_notes: "添付READMEの範囲では、各例の実行条件や依存関係、動作確認状況を確認できない。投稿者はローカルモデルを使いクラウドAPIに依存しないと説明しているが、READMEにはモデルや実行環境の詳細がない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124694172523434486"]
fetched_at: "2026-12-27T07:22:08.683719+00:00"
---

# RAG from Scratch

## 出来ること

- 公式READMEでは、文書の読み込み・分割、埋め込み生成、ベクトルストア、検索、再ランキング、クエリ前処理、ハイブリッド検索、複数クエリ検索、クエリ書き換えを、例とコード解説を通じて順に扱うと説明している。ローカルLLMを使う生成例も掲載対象としている。

## 目的・背景

- RAGの仕組みをブラックボックスにせず、開発者が実装を追いながら学べるようにすることがREADMEに示された目的。READMEは、外部知識を検索してモデルに渡し、回答生成に利用する流れを概説している。

## 依存関係

- 添付READMEの範囲では、プロジェクト全体の依存パッケージやバージョンは確認できない。

## 実行条件

- READMEはローカルコードとローカルLLMを説明しているが、必要なNode.jsやOS、モデル、ハードウェアの条件は添付範囲から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの学習パスに沿って、まず `examples/00_how_rag_works/` のコードと解説を読み、その後データ読み込み、チャンク分割、埋め込み、ベクトルストア、検索の各例へ進む。READMEにインストールや起動コマンドは示されていない。

## 変更履歴

- 2026-12-27: 初回登録
