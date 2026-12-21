---
name: "Claude Code Skills Collection"
genre: "coding-agent"
url: "https://github.com/chongdashu/cc-skills-nanobananapro"
repo: "chongdashu/cc-skills-nanobananapro"
license: "unknown"
stars: 144
language: "TypeScript"
created: "2025-12-25"
updated: "2025-12-25"
forks: 29
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 65
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は対象をAntigravity向けのスキル群として説明している一方、このリポジトリのREADMEはClaude Code向けと明記している。 READMEでは個別スキルのライセンス条件は各LICENSE.txtを参照するとしているが、添付READMEだけでは条件を特定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134582831880060979"]
fetched_at: "2026-12-21T03:33:35.526555+00:00"
---

# Claude Code Skills Collection

## 出来ること

- READMEによると、Claude Code向けの `nano-banana-builder`、`threejs-builder`、`frontend-design` スキルと、それらを順に使って作る中国の旧正月カード生成デモが含まれる。デモはGemini画像生成とThree.jsによる折りたたみ式カードの3Dプレビューを組み合わせる。

## 目的・背景

- READMEでは、ドメイン固有の再利用可能なスキルの例として紹介されている。

## 依存関係

- デモの実行手順に `npm install` と `GOOGLE_GENERATIVE_AI_API_KEY` の設定が記載されている。READMEには依存パッケージの詳細一覧はない。

## 実行条件

- README記載のデモ起動手順は、依存関係をインストールし、`.env.local` にGoogle Generative AI APIキーを設定して `npm run dev` を実行すること。READMEはAPIキーの取得条件や料金を説明していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルを使うには、プロジェクトの `.claude/skills/` にリポジトリ内の同ディレクトリをコピーし、Claude Codeで `/nano-banana-builder`、`/threejs-builder`、または `/frontend-design` を呼び出す。デモは `npm install`、`.env.example` を `.env.local` にコピー、`GOOGLE_GENERATIVE_AI_API_KEY` を設定してから `npm run dev` を実行する。

## 変更履歴

- 2026-12-21: 初回登録
