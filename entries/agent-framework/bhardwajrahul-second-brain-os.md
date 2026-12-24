---
name: "AI Second Brain"
genre: "agent-framework"
url: "https://github.com/bhardwajRahul/second-brain-os"
repo: "bhardwajRahul/second-brain-os"
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "README内でガイドが「65 pages」と「77 pages」の両方で説明されている。また、Quickstartのclone先とWeb版リンクは別所有者のundefined-ui/second-brain-osを指しており、本候補リポジトリとの内容・版の一致はREADMEだけでは確認できない。実用性や再現性は独立確認していない。"
stars: 2
forks: 0
open_issues: 0
size_kb: 2668
language: "HTML"
created: "2026-09-23"
updated: "2026-09-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:31:15.504854+00:00"
---

# AI Second Brain

## 出来ること

- READMEの説明では、保存した記事・動画・PDF・チャット書き出しなどをエージェントが取り込み、Markdownのwikiページに整理して既存ページとリンクする。質問への応答や、プロジェクト単位の作業領域も想定している。

## 目的・背景

- ブックマークやメモが蓄積しても、人手で分類・リンクする作業が続かず、知識として活用されにくいという課題に対し、その保守作業をエージェントに任せる構成を提案している。これはREADMEの説明であり、効果の独立検証はない。

## 依存関係

- READMEはObsidianとエージェントを前提としている。QuickstartはClaude Codeを起動し、vault内にskills・commands・agents・scriptsをコピーする手順を示す。MCP接続は任意とされる。

## 実行条件

- READMEのQuickstartは、リポジトリをcloneしてvault-template等をコピーし、Obsidianでvaultを開いてClaude Codeを起動する手順。WindowsではREADMEがpython3の代わりにpythonを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、リポジトリをcloneし、vault-templateとskills・commands・agents・scriptsを作業用vaultへコピーする。Obsidianでそのフォルダをvaultとして開き、Claude Codeを設定して起動する。続けて記事をraw/へ取り込み、/ingestを実行する手順が案内されている。

## 変更履歴

- 2026-12-24: 初回登録
