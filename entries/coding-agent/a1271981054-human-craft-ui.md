---
name: "human-craft-ui"
genre: "coding-agent"
url: "https://github.com/a1271981054/human-craft-ui"
repo: "a1271981054/human-craft-ui"
license: "MIT"
stars: 50
language: "Python"
created: "2026-12-15"
updated: "2026-12-20"
forks: 4
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 77
archived: false
flags: ["unverified"]
risk_notes: "設計品質の改善効果はREADMEにある作者の説明で、独立した実用評価は未確認。READMEに記載された個別依存先や参照資料の現行状態も未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138958413279162571"]
fetched_at: "2027-01-01T20:07:57.518284+00:00"
---

# human-craft-ui

## 出来ること

- READMEでは、モバイルアプリ、Webページ、AI Agent画面、SaaS管理画面、ポスターの新規設計・改版・コードレビューに使う、AI Agent向けUI設計・アートディレクション規範として説明されている。構図を先に検討してから色・文字・コンポーネントを決める5段階のワークフロー、工程上の制約、状態設計と動きの指針、複数Agentによるレビュー手順を含む。作者は、テンプレート的な画面を避けるための規範と説明しているが、改善効果は独立検証されていない。

## 目的・背景

- 作者は、縦一列の白いカードなどの定型的なUIに陥るのを避ける目的で、平面構図の発散を起点にデザインを組み立てる方針を示している。READMEによると、公開デザインサービスやプロジェクトの実践を整理・参照した独立したワークフロー規範で、参照元との公式な関係はない。

## 依存関係

- README記載の静的監査スクリプト `scripts/audit_ui_craft.py` はPython 3で動作し、第三者依存なしとされる。Agent Skills対応クライアントが必要で、例としてAntigravity、Codex、Claude Code、OpenCodeが挙げられている。

## 実行条件

- READMEはAgent Skills CLIによる導入、または共有・プロジェクト単位のスキルディレクトリへのGit cloneを案内している。監査スクリプトは `python3 scripts/audit_ui_craft.py path/to/your/src`、JSON出力は末尾に `--json` を付けて実行する。具体的な対応OSや各Agentクライアントの読み込み先はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨導入コマンドは `npx skills add a1271981054/human-craft-ui`。利用時は対応Agentクライアントで `human-craft-ui` とタスクを指定する。既存ソースの監査例は `python3 scripts/audit_ui_craft.py path/to/your/src`。

## 変更履歴

- 2027-01-01: 初回登録
