---
name: "Mistral Vibe"
genre: "coding-agent"
url: "https://github.com/mistralai/mistral-vibe"
flags: ["unverified"]
risk_notes: "投稿にあるArtificial Analysis Coding Agent Indexの点数変化と、v3.2.9の具体的な変更内容は、添付READMEでは確認できていない。"
repo: "mistralai/mistral-vibe"
stars: 5760
forks: 865
open_issues: 459
size_kb: 52291
language: "Python"
created: "2025-12-08"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 10
commits_90d: 26
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/superloulougo/status/2136462076382253259"]
fetched_at: "2026-12-25T14:18:57.453886+00:00"
---

# Mistral Vibe

## 出来ること

- ターミナル上で指示を受け、コードを読み、ファイルを編集し、コマンドを実行するコーディングエージェント。READMEでは、リスクのある操作の前に確認を求めると説明されている。

## 目的・背景

- ターミナルでのコーディング作業をエージェントに依頼するためのオープンソースツール。

## 依存関係

- READMEに具体的な依存パッケージ一覧の記載はない。

## 実行条件

- macOSまたはLinuxではインストールスクリプトを利用できる。Windowsではuvを先にインストールし、uv経由でmistral-vibeを導入する。READMEはPython 3.12以降のGIL有効ビルドを要件として案内し、インストール例ではPython 3.14を指定している。利用開始時にMistralアカウントまたはAPIキーでサインインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってOS別にインストールし、プロジェクト内で`vibe`を起動する。MistralアカウントまたはAPIキーでサインインし、`/help`でコマンドを確認する。

## 変更履歴

- 2026-12-25: 初回登録
