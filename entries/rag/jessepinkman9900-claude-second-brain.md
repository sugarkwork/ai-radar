---
name: "claude-second-brain"
genre: "rag"
url: "https://github.com/jessepinkman9900/claude-second-brain"
repo: "jessepinkman9900/claude-second-brain"
license: "MIT"
stars: 196
language: "JavaScript"
created: "2026-04-11"
updated: "2026-12-03"
forks: 29
open_issues: 4
commits_30d: 72
commit_cadence: "daily"
commits_90d: 72
size_kb: 49583
archived: false
flags: []
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2121245447939301425"]
fetched_at: "2026-12-11T16:15:28.008648+00:00"
---

# claude-second-brain

## 出来ること

- 記事、PDF、メモなどをAIエージェントが読み込み、要約・トピックページ・相互リンク・矛盾の指摘を含むwikiに整理する。qmdによるローカル検索と、wikiページを引用して質問に回答する機能をREADMEが説明している。

## 目的・背景

- 情報源を取り込み、後から出典付きで検索・質問できる、エージェントが維持する知識wikiを作る。READMEはKarpathyのLLMを使った知識管理の考え方に着想を得たとしている。

## 依存関係

- Node.js 22以上とAgent Skills対応エージェントが必要。Obsidianは任意。READMEによると、初回の`csb reindex`ではマシンごとに約2GBのモデルをダウンロードする。

## 実行条件

- Node.js 22以上。Agent Skills対応エージェントを用意する。Obsidianを使わずに利用することもできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx claude-second-brain`を実行し、4つのプロンプトに回答してbrainを作成する。2. `csb reindex`を実行して検索インデックスを作成する。初回は約2GBのモデルをダウンロードする。3. 記事を`raw-sources/articles/`に保存し、エージェントで`/brain-ingest`を実行する。4. `/brain-search`に質問を渡し、wikiページを引用した回答を得る。

## 変更履歴

- 2026-12-11: 初回登録
