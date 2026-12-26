---
name: "anti-ai-slop-ui"
genre: "coding-agent"
url: "https://github.com/rwcod/anti-ai-slop-ui"
repo: "rwcod/anti-ai-slop-ui"
license: "MIT"
stars: 2
language: "Python"
created: "2026-06-16"
updated: "2026-06-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 32
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:09:50.080289+00:00"
---

# anti-ai-slop-ui

## 出来ること

- 公式READMEによると、UIタスクを分類し、製品固有のビジュアル方針、デザイントークン、レイアウト方針を実装前に定める。既定的なUI表現を避けるためのチェック、UIの生成またはレビュー、AI Slop ScoreとDistinctiveness Scoreによる評価、必要に応じた修正を含む。任意のui_lint.pyは色や角丸、アイコン等のパターンをヒューリスティックに走査するもので、READMEは設計プロセスの代替ではないとしている。

## 目的・背景

- READMEでは、AIコーディングエージェントが一般的で見分けやすいUIを出す問題への対策として説明されている。評価スコアや品質改善の効果は作者の説明であり、独立した評価結果はREADMEに示されていない。

## 依存関係

- README記載の導入方法は `npx skills add rwcod/anti-ai-slop-ui -g -y`。ソースから導入する場合はGitで取得し、`python3 scripts/install_skill.py` を実行する手順が示されている。任意の検査スクリプトは `python3 scripts/ui_lint.py` で実行する。

## 実行条件

- READMEによると、Cursor、Claude Code、Codex、およびAgent Skills形式に対応するエージェントで利用できる。UIタスクのプロンプトでスキルを指定して使用する。対応OSや各ツールの詳細なバージョン条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドで導入し、UI作業の依頼時に「Use the anti-ai-slop-ui skill before implementing this UI」と指定する。READMEは、実装前に製品固有のビジュアル方針・デザイントークン・レイアウト方針を定義し、その後に実装する使い方を例示している。

## 変更履歴

- 2026-12-26: 初回登録
