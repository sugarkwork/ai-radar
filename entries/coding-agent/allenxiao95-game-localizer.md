---
name: "Game Localizer"
genre: "coding-agent"
url: "https://github.com/AllenXiao95/Game-Localizer"
repo: "AllenXiao95/Game-Localizer"
license: "GPL-3.0"
stars: 45
language: "Python"
created: "2026-08-10"
updated: "2026-12-24"
forks: 1
open_issues: 11
commits_30d: 31
commit_cadence: "daily"
commits_90d: 39
size_kb: 3759
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2136105827367100863"]
fetched_at: "2026-12-24T19:35:30.082958+00:00"
---

# Game Localizer

## 出来ること

- ゲーム更新時にSQLite翻訳メモリと新しいリソースを照合し、既存のレビュー済み訳を再利用します。注意が必要な項目を表示し、元の形式でローカライズ済みファイルを生成します。CLI、Webダッシュボード、Windowsアプリで利用でき、Gettext PO/MO、ParaTranz JSON、Paradox YAMLに対応します。

## 目的・背景

- ゲームの継続的な更新で翻訳済みテキストを再利用し、確認が必要な訳や未翻訳項目を把握するためのツールです。READMEによると、翻訳メモリを使い、全項目を網羅していればオフラインでビルドできます。

## 依存関係

- READMEのサンプル手順では、Python 3.10以上の仮想環境でリポジトリルートから `python -m pip install -e ".[all]"` を実行します。翻訳にOpenAI互換プロバイダーを使う場合は、プロジェクト設定にエンドポイント、モデルID、APIキー環境変数名を設定します。

## 実行条件

- CLIとWebダッシュボードはPython 3.10以上の仮想環境で実行する手順がREADMEにあります。WindowsアプリはWindows x64向けZIPから起動し、WebView2が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリルートでPython 3.10以上の仮想環境を有効化し、`python -m pip install -e ".[all]"` を実行します。
2. `cd projects/example` を実行します。
3. `localizer tm-onboard project.yaml` で翻訳メモリを準備します。
4. `localizer dashboard project.yaml` でダッシュボードを開きます。
5. 対象プロジェクトの翻訳をレビューし、未翻訳項目を手動または設定したプロバイダーで補完します。ビルド後はプレースホルダー、用語、残存する原文を確認します。

## 変更履歴

- 2026-12-24: 初回登録
