---
name: "TalyxTerminal"
genre: "finance-quant"
url: "https://github.com/TalyxTerminal/TalyxTerminal"
repo: "TalyxTerminal/TalyxTerminal"
license: "Apache-2.0"
stars: 48
language: "Python"
created: "2026-11-20"
updated: "2026-11-25"
forks: 6
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 19390
archived: false
flags: ["unverified"]
risk_notes: "米国株バックテストの無料データでは上場廃止銘柄が漏れ、米国・香港株の過去期間にも現在の業種分類を使う。空売り可能株の履歴がないため、空売り対象を借りられる前提で計算する。市場データ元ごとの利用規約を確認すること。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/_zheergen/status/2126553386581697007"]
fetched_at: "2026-11-28T08:13:32.755069+00:00"
---

# TalyxTerminal

## 出来ること

- チャート、インジケーター、アラート、定量リサーチとバックテスト、ポートフォリオ配分、マーケットデータ管理、AIエージェントをまとめて扱う金融端末。エージェントはデータ取得、チャート作成、インジケーター作成、バックテストを行い、設定した権限に応じて実行前に確認する。外部AIツールとのMCP接続にも対応するとREADMEは説明している。

## 目的・背景

- 利用者のPC上で動作するオープンな金融ワークスペースとして、複数のモジュールを共通の仕組みで連携させる設計。データは端末から各データ元へ直接取得し、取得後はローカル保存して読み込むとREADMEに記載されている。

## 依存関係

- ソースから起動する場合、README記載の手順ではuv、Python 3.13、npmが必要。Quantのランタイムファイルを含む完全な設定は開発ガイドを参照する。

## 実行条件

- READMEではWindows x64をサポート対象としている。インストーラーはReleasesから取得でき、ソースからは依存関係を同期し、web依存を導入してデスクトップホストを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows x64でソースから起動する場合:
```powershell
uv sync --python 3.13 --locked
npm --prefix web ci
.\.venv\Scripts\python.exe -m host.desktop
```
またはReleasesのインストーラーを実行する。

## 変更履歴

- 2026-12-04: 初回登録
