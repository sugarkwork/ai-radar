---
name: "Refactoring UI Skill"
genre: "coding-agent"
url: "https://github.com/edisonmbli/refactoring-ui-skill"
repo: "edisonmbli/refactoring-ui-skill"
license: "unknown"
stars: 571
language: "Python"
created: "2026-08-20"
updated: "2026-11-16"
forks: 38
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 225
archived: false
flags: ["unverified"]
risk_notes: "原書の著者とは無関係の独立プロジェクトで、原書著者の審査・推奨を受けていないとREADMEに記載。記載された診断・生成機能の実機動作は未確認。自然言語の対応範囲はREADMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/CY160909/status/2126440947286438307"]
fetched_at: "2026-11-28T15:31:45.841763+00:00"
---

# Refactoring UI Skill

## 出来ること

- READMEによると、このSkillはUIを生成するのではなく、デザインルールの適用と診断を行う。技術スタックを確認し、デスクトップとモバイルの幅でページを表示して、階層・間隔・タイポグラフィ・色・深度・画像・仕上げの順に走査し、ルール番号付きで重大度順の指摘を返すとしている。デザインシステム作成では、token JSON、Tailwindテーマ、CSS、DESIGN.md、preview.htmlを出力すると説明している。これらの動作はREADMEの説明であり、独立した実機確認ではない。

## 目的・背景

- READMEは、AIが局所的には妥当なHTML/CSSを書けても、画面全体の一貫性やデザイン判断が不足する問題を補うためのルール集・レビュー役として説明している。原書『Refactoring UI』の原則をもとにした独立プロジェクトで、READMEでは151ルールを収録すると述べている。

## 依存関係

- READMEによると、スクリプトはPython 3.9以上で、サードパーティ依存はない。Pythonがなくても色板アルゴリズムを手動で使う説明がある。Claude Code以外の助手では、SkillのMarkdownファイルとテンプレートを配置して利用する方法が記載されている。

## 実行条件

- README記載のClaude Codeプラグイン導入手順は `/plugin marketplace add edisonmbli/refactoring-ui-skill` の後に `/plugin install refactoring-ui`。通常のSkillとしてはリポジトリをcloneして `skills/refactoring-ui` を所定のSkillディレクトリへコピーする。Claude Code以外では、助手が読む指示ファイルにテンプレートを配置する方法が案内されている。視覚的な検証にはブラウザツールが必要で、ない場合はREADMEによると結論がソースコードのみの確認となり、`code-only` と表示される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは、README記載の `/plugin marketplace add edisonmbli/refactoring-ui-skill` と `/plugin install refactoring-ui` を実行する。通常のSkillとして使う場合はリポジトリをcloneし、`skills/refactoring-ui` をユーザーまたはプロジェクトの `.claude/skills/` にコピーする。

## 変更履歴

- 2026-12-04: 初回登録
