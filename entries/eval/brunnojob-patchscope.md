---
name: "PatchScope"
genre: "eval"
url: "https://github.com/brunnojob/patchscope"
repo: "brunnojob/patchscope"
stars: 558
forks: 103
open_issues: 5
size_kb: 5261
language: "JavaScript"
created: "2026-10-23"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 32
commits_90d: 32
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2133873860311388512"]
fetched_at: "2026-12-23T12:11:30.792939+00:00"
---

# PatchScope

## 出来ること

- READMEによると、Git差分から認証情報の混入、危険なワークフロー設定、未固定のAction、テスト削除などを検出する。Markdown、JSON、SARIFを出力できる。終了コードは閾値未満で0、入力・解析エラーで1、閾値以上の検出で2。検出結果は候補としてレビューが必要。

## 目的・背景

- コードレビューで見落としやすい変更を整理し、重大度に応じてCIを失敗させる用途。作者は合成トークンを使ったデモと、ロックファイル不足の再現例を掲載している。実機での独立検証は未実施。

## 依存関係

- READMEではGitとNode.js 22以降を要求。解析エンジンの実行時依存パッケージはゼロと説明されている。ローカル解析にAI/APIキーは不要。

## 実行条件

- ローカルのGit差分、パッチ、標準入力はインストール後オフラインで解析可能。GitHubの公開PR等を取得する場合はネットワークが必要。生成されるGitHub Actionはcontents: readとpull-requests: writeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリで `npx --yes github:brunnojob/patchscope` を実行。ステージ済み変更のみなら末尾に `scan --staged` を付ける。CI向け設定は `npx --yes github:brunnojob/patchscope init`。既定ではGitHub上のmainブランチを使用するため、固定した構成にはレビュー済みコミットSHAを指定する。

## 変更履歴

- 2026-12-23: 初回登録
