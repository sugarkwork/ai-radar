---
name: "learn-from-materials"
genre: "coding-agent"
url: "https://github.com/dmoshehun-prog/learn-from-materials"
repo: "dmoshehun-prog/learn-from-materials"
license: "MIT"
stars: 1707
language: "Python"
created: "2026-09-08"
updated: "2026-10-19"
forks: 163
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 22604
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/shenxiankk/status/2131244584638259693"]
fetched_at: "2026-12-27T20:41:57.277005+00:00"
---

# learn-from-materials

## 出来ること

- 書籍、PDF、スライド、Word文書、Webページ、複数素材を処理し、`.learnkb/`知識ベース、自己完結型の対話HTMLページ、同じ内容データから派生するMarkdownを生成する。Quick OverviewとSystematic Studyの2つの学習深度があり、PDFページ、PPTスライド、EPUB章単位の出典マッピングに対応。本文の事実、素材にない内容、モデル追加内容、外部確認済み内容を区別する。ページ自体がAIを実行する機能はない。

## 目的・背景

- 素材を体系的に学ぶ際の全体読了と、素早い概要把握の両方を支援し、生成内容の出典確認と素材由来の事実・モデル追加内容の分離を目指す。READMEは、Systematic Studyが素材を最後まで読み、網羅性を確認すると説明している。これはREADME上の機能説明であり、個別素材での独立検証結果ではない。

## 依存関係

- README記載では、依存関係の自動インストールは行わず、既定でオフライン動作。実行環境にはファイルを読めること、ローカルコマンドを実行できること、`SKILL.md`を認識できることが必要。添付READMEには個別の依存パッケージ一覧は確認できない。

## 実行条件

- READMEはPython 3.10+を掲示し、WorkBuddy、Codex、Claude Code、GitHub Copilot CLIなど、ファイルアクセス・ローカルコマンド実行・`SKILL.md`認識が可能なAgent環境での利用を説明している。ファイルシステムアクセスやPython実行のない純粋なチャット環境では、素材抽出、網羅性検証、HTML描画はできず、プロンプトワークフローの一部のみ利用可能とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の対象形式（PDF、EPUB、MOBI/AZW/AZW3、DOCX、PPTX/PPTM、HTML、Markdown、TXT、RTFなど）の素材を、対応するAgent環境でSkillに渡して処理する。生成物は知識ベース、対話型HTMLページ、Markdown。README添付内容には、インストールやコマンドの具体的な手順までは含まれていない。

## 変更履歴

- 2026-12-27: 初回登録
