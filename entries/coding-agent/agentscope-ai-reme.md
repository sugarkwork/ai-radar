---
name: "ReMe"
genre: "coding-agent"
url: "https://github.com/agentscope-ai/ReMe"
repo: "agentscope-ai/ReMe"
license: "Apache-2.0"
stars: 3946
language: "Python"
created: "2024-08-29"
updated: "2026-12-21"
forks: 377
open_issues: 105
commits_30d: 41
commit_cadence: "daily"
commits_90d: 100
size_kb: 105721
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはQuick Startの途中で終わっており、Hermes Agent連携の詳細なセットアップ手順は確認できない。READMEが説明する機能・評価値は作者側の記述であり、独立した動作検証ではない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135563155590054012"]
fetched_at: "2026-12-23T03:06:11.821463+00:00"
---

# ReMe

## 出来ること

- 会話やリソースからMarkdown形式のメモリを作成・検索・編集し、エージェント間で共有する基盤。READMEによると、BM25、任意の埋め込み検索、wikilink展開を使って関連する行単位の情報を取得する。Hermes Agent向けproviderはReMe HTTPサービスに接続し、モデル呼び出し前の自動検索とターン完了後の非同期auto_memoryを提供するとREADMEに記載されている。

## 目的・背景

- 永続メモリを通常のMarkdownファイルとして保存し、利用者が確認・編集・移動・同期・バックアップできるようにする。索引や生成メタデータは再構築可能とREADMEは説明している。

## 依存関係

- READMEのpip手順では `reme-ai[core]` をインストールする。ソースからStudioをビルドする場合はNode.js 22.13以降が必要。その他の依存関係はここで確認できたREADME抜粋からは特定できない。

## 実行条件

- Python 3.11以降。ソースからStudioをビルドする場合はNode.js 22.13以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のpipインストール手順: `pip install "reme-ai[core]"`。READMEはソースインストール手順も掲載しているが、Hermes Agent連携の詳細なセットアップ部分は添付範囲に含まれていない。

## 変更履歴

- 2026-12-23: 初回登録
