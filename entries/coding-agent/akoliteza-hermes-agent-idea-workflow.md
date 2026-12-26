---
name: "Hermes Agent Idea Workflow"
genre: "coding-agent"
url: "https://github.com/AkoliteZA/hermes-agent-idea-workflow"
repo: "AkoliteZA/hermes-agent-idea-workflow"
license: "MIT"
stars: 282
language: "unknown"
created: "2026-05-02"
updated: "2026-05-05"
forks: 26
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載は作者による説明であり、実環境での動作や再現性は独立検証されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136673388483530923"]
fetched_at: "2026-12-26T07:03:04.272578+00:00"
---

# Hermes Agent Idea Workflow

## 出来ること

- Hermes Agentで利用する再利用可能なスキル・ツールセットとして、アイデアを設計書、実装仕様、単一ファイルのエージェント向け引き継ぎ資料へ段階的に整理する。Lite Modeは簡易メモ、Full Modeはアイデア記録、設計書、任意のUI設計ブリーフ、実装仕様、引き継ぎ資料、仕様レビューを出力する構成。READMEでは、これは実装を実行する仕組みではなく、ビルド工程へ渡す前の資料を作るものと説明されている。

## 目的・背景

- 曖昧なアイデアから曖昧な実装指示が生じるのを避け、ユーザーの意図やUX方針を記録し、プロダクト検討と実装検討を分けたうえで、後続のコーディングエージェントが扱える仕様資料を作ることを目的としている。READMEはbetaと記載し、実際のアイデアとHermesセッションでのフィールドテストが必要としている。

## 依存関係

- READMEではHermes Agent向けスキルとして案内されている。Hermesの実行方法によっては、スキル読み込みに新しいHermesセッションが必要な場合がある。

## 実行条件

- READMEの手動導入例では、スキル一式を `~/.hermes/skills/idea-workflow/` に配置する。実行環境や追加依存パッケージの具体的な要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリ内の `idea-superpowers-suite`、`idea-to-design-doc`、`idea-to-ui-design-brief`、`idea-to-implementation-doc` をHermesのスキルディレクトリ `~/.hermes/skills/idea-workflow/` に配置する。READMEには `mkdir -p` と `cp -R` を使う手動導入例がある。
2. Hermesで「Use idea-workflow in Lite mode ...」または「Use idea-workflow in Full mode ...」のように依頼し、希望するモードでアイデアを整理する。
3. READMEによると、Hermesの起動方法によってはスキル読込に新しいセッションが必要。

## 変更履歴

- 2026-12-26: 初回登録
