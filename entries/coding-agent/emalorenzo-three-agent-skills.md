---
name: "Three Agent Skills"
genre: "coding-agent"
url: "https://github.com/emalorenzo/three-agent-skills"
repo: "emalorenzo/three-agent-skills"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は three-best-practices を「120+ rules」とするが、READMEは「100+ rules across 17 categories」と記載している。本文ではREADMEの表記を採用。 元投稿は three-best-practices を「120+ rules」と紹介しているが、READMEの記載は「100+ rules across 17 categories」。READMEの数値に合わせて記載した。READMEにない実行環境や各ルールの実用性は未確認。 GitHub APIでライセンスを確認できていません。"
stars: 86
forks: 10
open_issues: 0
size_kb: 211
language: "unknown"
created: "2026-01-16"
updated: "2026-01-28"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mikenevermiss/status/2122253049410302351"]
fetched_at: "2026-12-21T19:21:32.379628+00:00"
---

# Three Agent Skills

## 出来ること

- READMEによると、Three.js向けに100以上のルールを17カテゴリでまとめた `three-best-practices` と、React Three FiberおよびPoimandres関連向けに60以上のルールを11カテゴリでまとめた `r3f-best-practices` を提供する。前者はメモリ管理、レンダーループ、シェーダー、WebXRなど、後者は再レンダリング、useFrame、Drei、状態管理、物理演算などを扱う。

## 目的・背景

- Three.jsおよびReact Three Fiber開発時に、対応エージェントが参照するスキルとベストプラクティスを提供するリポジトリ。

## 依存関係

- READMEにはインストールコマンドとして `npx add-skill three-agent-skills` と `npx add-skill emalorenzo/three-agent-skills` が記載されている。その他の依存関係はREADMEで確認できない。

## 実行条件

- READMEはAgent Skills仕様をサポートするエージェントで利用できるとしており、Claude Code、Cursor、Codex、OpenCode、VS Code Copilotなどを例示している。個別の環境要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドで導入できる。全スキル一覧は `npx add-skill three-agent-skills --list`、個別導入は `npx add-skill three-agent-skills --skill three-best-practices` または `--skill r3f-best-practices`。

## 変更履歴

- 2026-12-22: 初回登録
