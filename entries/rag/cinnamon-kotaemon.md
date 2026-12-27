---
name: "kotaemon"
genre: "rag"
url: "https://github.com/Cinnamon/kotaemon"
repo: "Cinnamon/kotaemon"
license: "Apache-2.0"
stars: 25979
language: "Python"
created: "2024-03-25"
updated: "2026-07-14"
forks: 2182
open_issues: 285
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 45738
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131253643890340161"]
fetched_at: "2026-12-27T21:05:52.992026+00:00"
---

# kotaemon

## 出来ること

- 公式READMEは、文書を対象にしたRAG質問応答Web UIと、独自のRAGパイプラインを構築するためのフレームワークとして紹介している。ハイブリッド検索（全文検索とベクトル検索）と再ランキング、複数文書中の図表を扱うQA、引用箇所をブラウザー内PDFビューアーで確認する機能、質問分解やReAct・ReWOOなどのエージェント方式を記載。OpenAI、Azure、Cohere、OllamaなどのプロバイダーやローカルLLMへの対応もREADMEに記載されている。これらはREADME上の説明で、独立した性能評価を示すものではない。

## 目的・背景

- 文書を使うエンドユーザーのQAと、開発者によるRAGパイプライン構築の両方を支援するプロジェクトとして説明されている。GradioベースのUIをカスタマイズでき、GraphRAGのインデックス作成パイプラインも例として挙げられている。

## 依存関係

- README記載の基本要件はPython 3.10以上。Docker利用時はDockerが必要。PDF、HTML、MHTML、XLSX以外のファイルを処理する場合はUnstructuredが必要とされ、OSごとの導入手順は異なる。

## 実行条件

- Dockerでは`lite`と`full`イメージが案内され、`full`は追加ファイル形式向けのUnstructured関連パッケージを含む。READMEはLinux amd64とarm64をサポート・テスト対象として記載している。Dockerなしの場合、READMEにはuvでPython 3.10環境を用意する方法と、conda環境に`libs/kotaemon[all]`および`libs/ktem`をインストールする方法が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを使う方法では、公式READMEの例に従って`ghcr.io/cinnamon/kotaemon:main-lite`イメージをポート7860で起動し、表示されたWeb UIへアクセスする。Dockerなしの場合はリポジトリをcloneし、READMEにあるuvまたはcondaの手順でPython 3.10環境と依存パッケージを用意し、`.env.example`をもとに`.env`を作成する。

## 変更履歴

- 2026-12-27: 初回登録
