---
name: "Anything → NotebookLM"
genre: "other"
url: "https://github.com/joeseesun/qiaomu-anything-to-notebooklm"
repo: "joeseesun/qiaomu-anything-to-notebooklm"
license: "MIT"
stars: 6715
language: "Python"
created: "2026-01-25"
updated: "2026-10-22"
forks: 715
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 122
archived: false
flags: ["unverified"]
risk_notes: "付属README記載の機能範囲、対応サービス、生成例の実用性・再現性は独立に確認していない。READMEは15種類以上の入力元、300以上の有料サイト対応を主張するが、記載された手順や例からその網羅性・成功率は確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2134318087935611007"]
fetched_at: "2026-12-21T17:57:24.491754+00:00"
---

# Anything → NotebookLM

## 出来ること

- 作者のREADMEは、複数のウェブ・文書・音声などの内容を取得し、NotebookLMへアップロードして、ポッドキャスト、PPT、マインドマップ、Quiz、レポート等を生成するClaude Code Skillと説明している。入力元として微信、X、YouTube、ポッドキャスト、PDF、EPUB、Office文書などを挙げ、有料サイトのペイウォール回避機能も主張している。これらの対応範囲や生成結果は独立検証していない。

## 目的・背景

- 自然言語で内容の取得からNotebookLMへの取り込み、形式変換・生成までを自動化することを目的とする、とREADMEは説明している。

## 依存関係

- README記載の前提はPython 3.9以上とGit。導入時にinstall.shで依存関係をインストールし、MCPを設定する手順がある。小宇宙・喜馬拉雅・B站の音声転写には任意でGet笔记 APIのキーとクライアントIDを設定する。

## 実行条件

- READMEはClaude Codeのskillsディレクトリへの配置、依存関係のインストール、MCP設定後のClaude Code再起動を案内している。初回利用にはNotebookLMの認証が必要と記載。実行環境や各連携先での現在の利用条件は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `~/.claude/skills/`へ移動し、`git clone https://github.com/joeseesun/qiaomu-anything-to-notebooklm`を実行。2) リポジトリ内で`./install.sh`を実行。3) 表示に従ってMCPを設定し、Claude Codeを再起動。4) 初回に`notebooklm login`を実行し、`notebooklm list`で認証を確認する。手順の実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
