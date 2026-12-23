---
name: "MAGI"
genre: "rag"
url: "https://github.com/Misaka16384/magi"
flags: ["unverified"]
risk_notes: "ライセンスの利用条件は添付資料から確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "Misaka16384/magi"
stars: 8
forks: 1
open_issues: 0
size_kb: 32398
language: "Python"
created: "2026-05-26"
updated: "2026-09-17"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:49:05.521004+00:00"
---

# MAGI

## 出来ること

- READMEによると、PDF・LaTeX論文をObsidian互換の概念カードに変換し、SQLite知識グラフと根拠の追跡情報を管理する。全文検索とベクトル検索を組み合わせ、研究課題や判断の記録も扱う。

## 目的・背景

- 研究の知識、意図、検索状態をMELCHIOR・BALTHASAR・CASPERの三つに分けて永続化する設計。CLIが確定的な操作を担当し、エージェントが推論や執筆を担当する。

## 依存関係

- Ollamaはベクトル検索やローカルOCR、PandocはLaTeX・HTML取り込み、PopplerはPDFのOCR用描画に使用する。READMEでは外部ツールを任意とし、Ollamaが利用できない場合はBM25検索に縮退すると説明している。

## 実行条件

- READMEにはWindows、macOS、Linux向けの導入例がある。手動のpipx導入にはPython 3.10以上が必要。uvによる導入も案内されている。外部モデルによるレビューには費用が発生すると記載されている。

対応言語: WebUIは中国語・英語の切り替えに対応すると作者が記載。論文処理の対応自然言語は不明。（出典: https://github.com/Misaka16384/magi）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pipxがある環境で `pipx upgrade --install magi-research` を実行する。研究用ディレクトリを作成して移動し、`magi init` を実行する。必要に応じて `magi ingest url 2609.14858 --go` で論文を取り込み、`magi sync` で状態を確認する。

## 変更履歴

- 2026-12-23: 初回登録
