---
name: "Vera"
genre: "coding-agent"
url: "https://github.com/VeraTools/vera"
repo: "VeraTools/vera"
license: "MIT"
stars: 159
language: "Rust"
created: "2026-03-22"
updated: "2026-11-18"
forks: 20
open_issues: 4
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 56
size_kb: 9204
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者側の測定報告で、独立検証ではない。対応する自然言語はREADMEから確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120669148690702610"]
fetched_at: "2026-12-04T17:24:25.578201+00:00"
---

# Vera

## 出来ること

- READMEによると、VeraはAIコーディングエージェントやターミナル利用者向けのコード検索・構造ナビゲーションツール。索引から関連する関数、クラス、呼び出し箇所を順位付けし、ファイルパスと行範囲を返す。BM25とベクトル検索、任意の再ランキング、Tree-sitterによるコード構造の分割、シンボル定義・参照などの構造検索を備える。READMEは65言語の対応を掲げ、うち54言語ではTree-sitterによるASTチャンク化と説明している。

## 目的・背景

- READMEでは、見慣れないリポジトリで広範な検索や関連ファイルの読み込み、呼び出し経路の追跡に費やすエージェントのコンテキストを減らすことを目的としている。README中の速度・索引規模の数値は作者による報告である。

## 依存関係

- READMEによると、Veraは単一のネイティブバイナリとして提供され、プロジェクトごとの索引を`.vera/`に保存する。索引作成、保存、キーワード検索、コード対応ランキングはローカルで動作する。埋め込みはCPU上のローカルモデル`potion-code-16M-v2`（初回ダウンロード後はオフライン利用可）、またはQwen3 embeddingsと再ランキングなどのOpenAI互換API経由で実行できる。

## 実行条件

- READMEにはnpx、bunx、uvxを使ったCLI導入手順がある。モデル設定後、対象リポジトリのルートで`vera index .`を実行し、`vera search "検索したい内容"`で検索する。シェル対応エージェントでは`vera agent install`、MCP対応クライアントでは`vera mcp`を使う方法も記載されている。OS別の詳細な対応条件はREADME本文だけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`npx -y @vera-ai/cli install`で導入し、`vera setup`でバックエンドを設定。その後、対象リポジトリで`vera index .`を実行し、`vera search "where expired sessions are cleaned up"`のように検索する。

## 変更履歴

- 2026-12-04: 初回登録
