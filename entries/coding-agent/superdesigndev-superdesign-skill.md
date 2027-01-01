---
name: "Superdesign Skill"
genre: "coding-agent"
url: "https://github.com/superdesigndev/superdesign-skill"
repo: "superdesigndev/superdesign-skill"
license: "MIT"
stars: 1250
language: "JavaScript"
created: "2026-01-21"
updated: "2026-08-21"
forks: 101
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1083
archived: false
flags: ["unverified"]
risk_notes: "UIやグラフィックの品質に関する説明はREADME上の作者の主張で、独立した実測ではない。実用性・再現性も未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138882772701708609"]
fetched_at: "2027-01-01T18:29:39.414537+00:00"
---

# Superdesign Skill

## 出来ること

- READMEによると、コーディングエージェントからデザイン方針の探索、デザインシステム設定、UI・スライド・グラフィックの生成と反復を行うスキル。既存コードを参照してデザイン案を作り、分岐して調整できると説明されている。これらの品質・効果は作者の説明で、独立検証はない。

## 目的・背景

- 開発者がコーディングエージェントを使い、既存のデザインシステムやコードの文脈を踏まえたUIなどを作成するためのデザイン支援ツールとして公開されている。

## 依存関係

- README記載の導入手順では、スキル導入にnpx skillsまたはClaude Codeのプラグイン機能を使い、別途 `@superdesign/cli` をnpmでグローバルインストールする。利用開始手順に `superdesign login` が含まれる。

## 実行条件

- READMEはClaude Code、Cursor、Codexなど70以上のコーディングエージェントで利用可能と説明している。CLIのインストールとログインが案内されている。対応環境の詳細条件や利用料金は、添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 一般のコーディングエージェントでは `npx skills add superdesigndev/superdesign-skill` を実行し、`npm install -g @superdesign/cli@latest` と `superdesign login` を行う。エージェントに `/superdesign improve the design of my dashboard` などと依頼する。Claude CodeではREADME記載のプラグイン導入手順を使う。

## 変更履歴

- 2027-01-01: 初回登録
