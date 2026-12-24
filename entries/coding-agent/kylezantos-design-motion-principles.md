---
name: "Design Motion Principles"
genre: "coding-agent"
url: "https://github.com/kylezantos/design-motion-principles"
repo: "kylezantos/design-motion-principles"
license: "MIT"
stars: 1781
language: "HTML"
created: "2026-01-14"
updated: "2026-05-30"
forks: 146
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 286
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:33:58.250631+00:00"
---

# Design Motion Principles

## 出来ること

- インタラクティブなUI部品をモーション付きで作成する「Create」と、既存のモーション設計を監査する「Audit」の2モードを提供する。READMEによると、CreateはReact、Framer Motion、CSS、HTMLでの生成に対応し、Auditはアニメーション不足や一般的な品質上の問題を調べ、HTMLレポートまたは端末向けMarkdownレポートを出力する。

## 目的・背景

- プロジェクトの文脈に応じて、Emil Kowalski、Jakub Krehel、Jhey Tompkinsの公開されたモーション設計の考え方を参照し、複数の設計視点を使って作成・監査を支援する。READMEは、スキルが各デザイナー本人の執筆・承認によるものではなく、公開資料を解釈・整理した独自の統合であると説明している。

## 依存関係

- READMEには外部ライブラリ等の必須依存関係の一覧は記載されていない。Createの出力先例としてReact、Framer Motion、CSS、HTMLを挙げている。

## 実行条件

- READMEはClaude Code、Cursor、WindsurfなどのAIコーディングアシスタントで利用できるとしている。インストール例は「npx skills add kylezantos/design-motion-principles」。対応OSや必要なNode.js等の詳細条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add kylezantos/design-motion-principles` でインストールする。
2. 利用中のコーディングアシスタントに、アニメーション付きコンポーネントの作成またはコードベースのモーション監査を自然言語で依頼する。
3. 監査結果は既定でHTMLレポート、`--terminal` 指定時は端末向けMarkdownレポートとして出力されるとREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
