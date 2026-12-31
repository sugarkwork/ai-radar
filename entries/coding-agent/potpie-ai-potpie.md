---
name: "Potpie"
genre: "coding-agent"
url: "https://github.com/potpie-ai/potpie"
flags: ["unverified"]
risk_notes: "READMEでは対応OS・必要バージョンや、ダウンロードする埋め込みモデルの詳細は確認できない。"
repo: "potpie-ai/potpie"
stars: 5834
forks: 707
open_issues: 80
size_kb: 65410
language: "Python"
created: "2024-08-12"
updated: "2026-12-30"
archived: false
license: "Apache-2.0"
commits_30d: 87
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138402547362852865"]
fetched_at: "2026-12-31T14:47:31.212526+00:00"
---

# Potpie

## 出来ること

- プロジェクトごとのコンテキストグラフを作成し、コードと関連する決定、過去の修正、担当者、規約を結び付ける。各事実には出典参照を保持する。READMEによるとClaude Code、Codex、Cursor、OpenCodeがタスク前にグラフを読み、作業後に学んだ内容を記録する。

## 目的・背景

- READMEでは、人とコーディングエージェントが同じCLIコマンドを使い、プロジェクトの知識を参照・記録できる仕組みとして説明されている。

## 依存関係

- READMEの導入手順ではRustのCargoを使ってCLIをインストールする。初回セットアップで埋め込みモデルをダウンロードし、デーモンを起動する。Pythonからデーモンを呼ぶ場合は別のPython SDKが案内されている。

## 実行条件

- READMEにOSやバージョンの明記はない。ローカル利用にはPotpieアカウント不要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cargo install potpie --locked` でインストール。2. 対象リポジトリで `potpie setup --agent codex` を実行し、利用エージェント名を指定する。3. 同じリポジトリでエージェントを開き、Potpieを使うよう依頼する。4. グラフを閲覧する場合は `potpie ui` を実行する。

## 変更履歴

- 2026-12-31: 初回登録
