---
name: "BeeCode"
genre: "coding-agent"
url: "https://github.com/egorVasile/beecode"
repo: "egorVasile/beecode"
license: "GPL-3.0"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "対応する自然言語はREADMEで確認できず不明。利用可能なモデルや料金はプロバイダーによって異なる。"
stars: 16
forks: 1
open_issues: 0
size_kb: 26476
created: "2026-09-19"
updated: "2026-11-24"
commits_30d: 6
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120403720185979377"]
fetched_at: "2026-12-01T19:18:09.119261+00:00"
---

# BeeCode

## 出来ること

- 自然言語でタスクを指示し、エージェントにファイルの確認・編集、プロジェクト内検索、コマンド実行をさせられる。ツール権限は設定可能。OpenAI互換プロバイダーまたは組み込みプロバイダーを選べる。スキル、プラグイン、MCPサーバーで拡張できる。デスクトップ版はプロジェクトごとにチャットやサブエージェントをまとめ、ツール呼び出しと結果を確認できる。

## 目的・背景

- ターミナルおよびWindowsデスクトップで、コード作業をAIエージェントに依頼するためのツール。

## 依存関係

- デスクトップ版はRustシェルとWebView2を使用し、Python 3.10以降が必要。初回起動時にPython環境を作成し、依存関係をダウンロードする場合がある。CLIもPython 3.10以降が必要。

## 実行条件

- Windowsデスクトップ版ではインストーラーを実行後、Settings → Providersでプロバイダーとモデルを選ぶ。CLIはpipでGitHubリポジトリからインストールし、対象プロジェクトのディレクトリでbeecodeを実行する。利用可能なモデルと費用はプロバイダーに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows: GitHub ReleasesからBeeCode.Rust.Setup.5.0.3.exeを取得して実行し、BeeCodeのSettings → Providersでプロバイダーとモデルを選ぶ。CLI: `pip install git+https://github.com/egorVasile/beecode.git` を実行し、対象プロジェクトで `beecode` を起動する。

## 変更履歴

- 2026-12-04: 初回登録
