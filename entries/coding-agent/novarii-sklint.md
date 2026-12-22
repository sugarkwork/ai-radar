---
name: "sklint"
genre: "coding-agent"
url: "https://github.com/novarii/sklint"
repo: "novarii/sklint"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値は作者による報告で、独立した再現確認はない。APIキーを使う各バックエンドの料金、無料枠の継続条件や利用上限はREADMEから確認できない。"
stars: 0
forks: 0
open_issues: 0
size_kb: 3195
language: "Go"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
commits_30d: 96
commits_90d: 96
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134280205610950672"]
fetched_at: "2026-12-21T20:12:48.328467+00:00"
---

# sklint

## 出来ること

- 第三者のエージェント用 `SKILL.md` を監査し、プロンプトインジェクションなどの攻撃を検出した場合は書き込みを拒否する。自己更新指示は `sklint pull` を使う指示に置き換え、純粋なテレメトリーや宣伝の行は削除し、実用文書と混在する場合などはレビュー対象として報告する。READMEによれば、変更対象の行範囲を編集し、未変更行はバイト単位で保持する（削除箇所の周囲の空行は整理される場合がある）。

## 目的・背景

- インストールした第三者スキルに、エージェントへの指示上書き、自己更新、不要なテレメトリーや宣伝が含まれる場合を監査・処理するツール。READMEには、モデルがブロック単位で判定し、通常のコードがそのスコアから処理を決める仕組みと、モデル回答が欠落または無効なら通過扱いにせずエラーにする仕様が記載されている。READMEのベンチマークでは100件のskills.shスキルを対象にした作者報告として、誤ったBLOCKがなかったことなどを述べている。

## 依存関係

- Go製。READMEはゼロ依存と表示している一方、利用にはバックエンド用APIキーが必要としている。例として `GEMINI_API_KEY`、`TYPESAFE_API_KEY`、`OPENROUTER_API_KEY`、`OPENAI_API_KEY`、`GROQ_API_KEY` を挙げている。

## 実行条件

- Goでインストールする場合は `go install github.com/novarii/sklint/cmd/sklint@latest`。READMEは任意のエージェントスキル導入方法として `npx skills add novarii/sklint` も掲載している。利用には選択したバックエンドのAPIキーが必要。OS別の対応条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `go install github.com/novarii/sklint/cmd/sklint@latest` でインストールする。
2. 利用するバックエンドのAPIキーを設定する。例: `export GEMINI_API_KEY=...`。
3. `sklint lint ~/.agents/skills/` で監査する。
4. 必要に応じて `sklint strip -w path/SKILL.md` でファイルを処理する。READMEによれば、BLOCKがあるファイルには書き込まない。

## 変更履歴

- 2026-12-22: 初回登録
