---
name: "Paseo"
genre: "coding-agent"
url: "https://github.com/getpaseo/paseo"
repo: "getpaseo/paseo"
license: "unknown"
stars: 28941
language: "TypeScript"
created: "2025-10-13"
updated: "2026-12-26"
forks: 3634
open_issues: 2141
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 312990
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載ではlicenseが確認できないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/kevinlu310/status/2136762185015775261"]
fetched_at: "2026-12-26T10:18:57.187180+00:00"
---

# Paseo

## 出来ること

- Claude Code、Codex、Copilot、OpenCodeなどのコーディングエージェントを共通の環境から利用できる。複数のエージェントをそれぞれのworktreeで並行実行し、ファイル編集、差分レビュー、プルリクエスト、ターミナルを扱う。デスクトップ、モバイル、Web、CLIに対応するとREADMEに記載されている。

## 目的・背景

- エージェント、エディター、ターミナル、差分、プルリクエスト、ブラウザーをまとめた開発環境として紹介されている。READMEは、同一マシンまたは複数マシン上で複数エージェントを動かし、各エージェントを個別のworktreeで作業させる用途を説明している。

## 依存関係

- 利用には、認証情報を設定した対応エージェントCLIが少なくとも1つ必要。READMEにはClaude Code、Codex、GitHub Copilot、OpenCodeなどが例示されている。

## 実行条件

- デスクトップアプリはダウンロードして起動する方法がREADMEに記載されている。サーバー利用ではNode.jsのnpm経由で `@getpaseo/cli` をインストールし、`paseo` を起動する手順がある。DockerでデーモンとセルフホストWeb UIを実行する例も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サーバーでCLIを使う場合は、`npm install -g @getpaseo/cli` を実行してから `paseo` を起動する。事前に少なくとも1つの対応エージェントCLIと認証情報を用意する。デスクトップ利用ではREADME記載の配布ページまたはGitHub Releasesからアプリを取得して起動する。

## 変更履歴

- 2026-12-26: 初回登録
