---
name: "Design Slop"
genre: "coding-agent"
url: "https://github.com/wpgaurav/design-slop"
repo: "wpgaurav/design-slop"
license: "MIT"
stars: 7
language: "Shell"
created: "2026-07-25"
updated: "2026-09-12"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 41
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:09:44.667071+00:00"
---

# Design Slop

## 出来ること

- Webサイト、ランディングページ、ダッシュボード、WordPressブロック、UIコンポーネントを対象に、一般的な見た目のパターンや具体的な設計上の問題をエージェントに監査させるスキル。READMEでは、階層、製品文脈、アクセシビリティ、レスポンシブ対応、パフォーマンス、信頼性、実装上の問題を確認対象としている。監査結果は重大度、根拠、影響、修正案、確認すべき状態・画面幅の形式でまとめる。

## 目的・背景

- READMEは、デザインの評価を好みだけに寄せず、具体的な失敗と利用者への影響に基づいて改善することを目的としている。カードの過剰な入れ子、汎用的なグラデーション、実在しないダッシュボード表示、未実装の状態表示、モバイルでの不具合、アクセシビリティ上の問題などを例示する。

## 依存関係

- READMEには、実行時依存パッケージの記載はない。スキル本体はMarkdownと説明されている。

## 実行条件

- READMEにはClaude Code、OpenAI Codex、Cursor向けのインストール例がある。ほかのエージェントやエディターでは、SKILL.mdとreferences内の2ファイルを読み込むよう案内されている。インストーラーは標準のユーザーディレクトリへコピーし、DESIGN_SLOP_INSTALL_DIRでインストール先を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、対象に応じて `./install.sh claude`、`./install.sh codex`、`./install.sh cursor` のいずれかを実行する。利用時は、対象のページやコンポーネントを指定して監査を依頼し、各指摘の重大度・根拠・影響・最小限の修正案・確認条件を出させる。

## 変更履歴

- 2026-12-26: 初回登録
