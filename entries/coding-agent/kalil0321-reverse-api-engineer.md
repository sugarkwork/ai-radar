---
name: "Reverse API Engineer"
genre: "coding-agent"
url: "https://github.com/kalil0321/reverse-api-engineer"
repo: "kalil0321/reverse-api-engineer"
license: "MIT"
stars: 6476
language: "Python"
created: "2025-12-23"
updated: "2026-12-20"
forks: 665
open_issues: 17
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 51056
archived: false
flags: ["unverified"]
risk_notes: "生成されたクライアントの実用性・再現性は独立に確認していません。READMEに記載された機能・効果は作者側の説明です。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134577295025455185"]
fetched_at: "2026-12-21T03:57:13.031651+00:00"
---

# Reverse API Engineer

## 出来ること

- Webサイトをブラウザーで操作して通信をHARファイルに記録し、その通信をもとにPython、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShellのAPIクライアントを生成するとREADMEは説明しています。生成物の実用性や動作は独立検証していません。

## 目的・背景

- READMEは、DevToolsで通信を手作業で確認し、cURLをコピーしてクライアントを組み立てる作業を減らすことを目的として説明しています。

## 依存関係

- READMEによると、Python 3.11以降が対象です。既定のagentモードはnpx経由のブラウザーツールを使い、追加のPythonパッケージは不要とされています。manualモードには任意の[manual]追加パッケージとPlaywright Chromiumが必要です。READMEには複数のagent providerごとの追加条件も記載されています。

## 実行条件

- README記載の基本導入手順は `uv tool install reverse-api-engineer`（または `pip install reverse-api-engineer`）です。起動は `reverse-api-engineer`。manualモードでは `uv tool install "reverse-api-engineer[manual]"`（またはpipで同じ追加パッケージを導入）後、`playwright install chromium` を実行します。agentモードのproviderによってNode.js、Chrome、またはブラウザーツールの条件が異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、`reverse-api-engineer` を起動し、`fetch all apple jobs from their careers page` のように目的を入力します。ブラウザーでサイトを操作して閉じると、例では `./scripts/apple_jobs_api/` にクライアント、README、利用例が生成されます。これはREADME掲載の手順例であり、実行結果を独立確認したものではありません。

## 変更履歴

- 2026-12-21: 初回登録
