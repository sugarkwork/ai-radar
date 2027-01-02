---
name: "hermes-vault-memory"
genre: "rag"
url: "https://github.com/roborick/hermes-vault-memory"
flags: ["unverified"]
risk_notes: "READMEの評価結果はリポジトリ作者による報告で、独立した再現確認はしていない。評価は主に作者本人の約1か月分の履歴と42問などに基づき、別の利用者やデータで同じ結果になるとは確認できない。README抜粋には導入手順、対応OS、依存関係の詳細が含まれていない。"
repo: "roborick/hermes-vault-memory"
stars: 38
forks: 3
open_issues: 3
size_kb: 801
language: "Python"
created: "2026-12-07"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 48
commits_90d: 48
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130150500964139141"]
fetched_at: "2027-01-02T07:55:35.822479+00:00"
---

# hermes-vault-memory

## 出来ること

- Hermes agent向けの記憶比較実験と、その結果生まれたプラグイン。READMEでは、セッションごとにMarkdownノートを保存し、SQLite FTS5/BM25のローカル全文索引で検索する方式を説明している。作者の評価では、言い換えられた質問や変化した事実の検索が弱点。

## 目的・背景

- 複数の記憶方式を、作者自身の実際のエージェント作業履歴などで比較することが目的。READMEによると、元の42問では同一ラウンド内で単純なノートフォルダーを有意に上回る方式はなく、同じ33,000文字のコンテキスト予算でノート方式は77%。作者は上位方式を明確な順位ではなく同程度として扱っている。

## 依存関係

- README抜粋では、ノート検索にSQLite FTS5/BM25を使うと説明されている。完全な依存パッケージ一覧は確認できない。

## 実行条件

- READMEではローカル全文索引を使い、サーバー不要、保存時のLLM呼び出し不要と説明している。対応OS、Pythonなどの実行環境要件、Hermesの対応版は提示されたREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋にはインストールや設定の手順がない。

## 変更履歴

- 2027-01-02: 初回登録
