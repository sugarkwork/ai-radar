---
name: "CodeSight"
genre: "coding-agent"
url: "https://github.com/Houseofmvps/codesight"
repo: "Houseofmvps/codesight"
license: "MIT"
stars: 1445
language: "TypeScript"
created: "2026-04-04"
updated: "2026-07-27"
forks: 128
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 847
archived: false
flags: ["unverified"]
risk_notes: "トークン削減量、処理時間、検出精度、対応プロジェクト数などの数値・効果はREADMEの作者側の説明で、独立した実測は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131788418162024667"]
fetched_at: "2026-12-27T07:58:59.760609+00:00"
---

# CodeSight

## 出来ること

- READMEによると、CodeSightはコードベースを解析して構造化したMarkdown資料やWikiを生成する。`npx codesight --wiki`で`.codesight/wiki/`を作成し、`--init`で各種AIコーディングツール向けの設定ファイルを生成、`--mcp`でMCPサーバーとして起動できる。ファイルの影響範囲表示や、Markdownノートを対象とするknowledge modeも案内されている。

## 目的・背景

- 作者は、AIアシスタントが会話ごとにプロジェクト全体を読み直す手間を減らす目的を説明している。Wikiはコード構造をもとに記事を作り、セッション開始時に短い索引を読み、必要な記事を参照する設計として紹介されている。トークン削減量や約200msという処理時間はREADME記載の説明で、独立検証は確認していない。

## 依存関係

- READMEには依存関係0と記載されている。Node.js 18以上が実行条件として記載されている。

## 実行条件

- README記載の基本手順は、プロジェクトのルートで`npx codesight`を実行すること。APIキーは不要と説明されている。Claude Code、Cursor、GitHub Copilot、OpenAI Codex、Windsurf、Cline、Aiderなどとの利用がREADMEに挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上の環境で対象プロジェクトのルートを開き、`npx codesight`を実行する。Wikiを作る場合は`npx codesight --wiki`を使う。

## 変更履歴

- 2026-12-27: 初回登録
