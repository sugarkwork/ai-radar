---
name: "文译（Wenyi）"
genre: "other"
url: "https://github.com/BigDawnGhost/wenyi"
repo: "BigDawnGhost/wenyi"
license: "GPL-3.0"
stars: 3051
language: "Python"
created: "2026-06-14"
updated: "2026-12-15"
forks: 242
open_issues: 30
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16941
archived: false
flags: ["unverified"]
risk_notes: "翻訳品質は選択したモデルに依存し、重要な箇所は利用者が確認するようREADMEに記載。PDFは変換方法により追加のAPIキーが必要。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/bkdgiffug/status/2121631240340005316"]
fetched_at: "2026-12-15T20:22:07.356062+00:00"
---

# 文译（Wenyi）

## 出来ること

- 書籍や長文を翻訳するデスクトップアプリ、CLI、セルフホストWebワークスペースを提供。EPUB、DOCX、HTML、FB2、TXT、Markdownなどを扱い、翻訳、推敲、全体の校正、各種形式へのエクスポートを行う。EPUBは元のスタイル、画像、目次、リンクを可能な範囲で保持するとREADMEに記載。

## 目的・背景

- 小説、社会科学書、ノンフィクションなど長文の翻訳を、作品全体の文脈を踏まえて行うための個人プロジェクト。章の要約や書籍概要、用語の収集と整合性確認、翻訳後の校正機能を備えるとREADMEに説明がある。

## 依存関係

- デスクトップ版はインストーラーに実行に必要なものを含む。翻訳には利用者が選ぶモデルサービスを使い、プロジェクトのテキストはそのサービスへ送信される。CLIの手順にはPython 3.10以降とuvが必要。

## 実行条件

- デスクトップ版はWindows、macOS、Linux向けの配布物が案内されている。設定でプロバイダーを選択し、必要な場合はAPIキーを設定する。CLIはPython 3.10以降とuvを使い、設定を確認してプロバイダーのキーを設定する。PDF入力はMinerUが既定でAPIキーが必要。BabelDOCは任意で、テキストレイヤーが必要。

対応言語: READMEの本文では入出力の自然言語対応範囲は明示されていない。（出典: https://github.com/BigDawnGhost/wenyi）
日本語対応: 不明。READMEでは日本語を含む対応言語の明示は確認できない。（出典: https://github.com/BigDawnGhost/wenyi）

## 最短手順

- デスクトップ版: GitHub ReleasesからOSに対応するwenyi-desktopパッケージを取得し、Settings → Models & connectionsでプロバイダーを選択、必要なAPIキーを設定して保存する。プロジェクトを作成して書籍を読み込み、翻訳・校正後にエクスポートする。CLI: Python 3.10以降とuvを用意し、`uv tool install wenyi-cli`、`wenyi models list`を実行。生成されたconfig.yamlを確認し、プロバイダーのキーを設定して`wenyi translate book.epub`を実行する。

## 変更履歴

- 2026-12-15: 初回登録
