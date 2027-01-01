---
name: "fff"
genre: "coding-agent"
url: "https://github.com/dmtrKovalenko/fff"
repo: "dmtrKovalenko/fff"
license: "MIT"
stars: 11396
forks: 495
open_issues: 100
size_kb: 14779
language: "Rust"
created: "2025-07-31"
updated: "2026-12-31"
archived: false
commits_30d: 34
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137806041278492698"]
fetched_at: "2027-01-01T08:29:34.141786+00:00"
---

# fff

## 出来ること

- READMEによると、MCPサーバーは常駐Rustインデックスを使い、`grep`、`find_files`、`multi_grep`を提供する。パス・内容検索、定義検索、パスやglobによる絞り込みに対応。READMEにはPi向けの`ffgrep`設定・検索記法も記載されている。

## 目的・背景

- READMEでは、人やAIエージェント、コードエディターで繰り返し使うファイル検索を高速化するツールキットと説明されている。

## 依存関係

- READMEのCodex設定では、インストール済みの`fff-mcp`バイナリをMCPサーバーとして登録する。その他の必須依存関係は、確認できたREADMEの範囲では不明。

## 実行条件

- READMEにLinux/macOS向けインストーラー、Windows PowerShell向けインストーラー、macOS/Linux向けHomebrewの手順がある。Codexで使う場合はサーバー登録後に再起動または新しいタスクを開始する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCodex向け手順では、Homebrewまたはインストーラーで`fff-mcp`を導入し、`codex mcp add fff -- <インストール済みバイナリの絶対パス>`で登録する。Codexを再起動または新しいタスクで開始し、エージェントに「use fff」と指示する。インストール用スクリプトを使う前に内容を確認できるともREADMEに記載されている。

## 変更履歴

- 2027-01-01: 初回登録
