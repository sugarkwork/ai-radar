---
name: "PPT Agent Skill"
genre: "coding-agent"
url: "https://github.com/Akxan/ppt-agent-skill"
flags: ["unverified"]
risk_notes: "対応OSと、入力・生成に使える自然言語はREADMEの提供範囲では確認できない。"
repo: "Akxan/ppt-agent-skill"
stars: 283
forks: 53
open_issues: 0
size_kb: 50050
language: "HTML"
created: "2026-03-20"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:37:45.525770+00:00"
---

# PPT Agent Skill

## 出来ること

- 作者によると、要件の聞き取りから資料収集、構成、HTMLデザイン、SVG・編集可能なPPTXへの変換までを支援するClaude Code Skill。26種類のスタイルと18種類のデータ可視化を用意している。PPTXのテキストや図形は編集可能と説明されている。

## 目的・背景

- スライドの構成とデザインを、調査から後処理まで一連の工程として進めるためのリポジトリ。品質やPowerPoint上の動作に関するREADMEの記述は作者による報告であり、独立した実測は行っていない。

## 依存関係

- READMEによると、SVG・PPTXの出力にはPython 3.9以上、python-pptx、lxml、Pillow、Node.js 18以上を使用する。html2svg.pyの初回実行時にはPuppeteerが自動インストールされ、約600 MBのChromeがダウンロードされる。

## 実行条件

- Claude Codeのskillsディレクトリに配置して新しいセッションを開始する。READMEでは、出力用の依存関係がない場合もHTMLプレビューは提供されるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリを ~/.claude/skills/ppt-agent-skill にクローンしてClaude Codeの新しいセッションを開き、作りたいプレゼンテーションを依頼する。プロジェクト単位で使う場合は、そのルートの .claude/skills/ppt-agent-skill に配置する。

## 変更履歴

- 2026-12-30: 初回登録
