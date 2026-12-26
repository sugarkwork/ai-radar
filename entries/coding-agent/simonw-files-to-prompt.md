---
name: "files-to-prompt"
genre: "coding-agent"
url: "https://github.com/simonw/files-to-prompt"
repo: "simonw/files-to-prompt"
license: "Apache-2.0"
stars: 2813
language: "Python"
created: "2024-03-22"
updated: "2025-02-19"
forks: 195
open_issues: 43
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 49
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は指定言語のコード抽出に対応すると述べていますが、READMEで確認できる絞り込み指定は拡張子です。言語名による選択機能はREADMEに記載されていません。 投稿は「指定した言語のコードだけを抽出」と説明していますが、READMEで確認できるのは拡張子による絞り込み（-e/--extension）です。言語指定フィルターの有無はREADMEから確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2123830231698182651"]
fetched_at: "2026-12-26T03:40:07.789843+00:00"
---

# files-to-prompt

## 出来ること

- ファイルやディレクトリの内容を、相対パスを付けて一つの出力にまとめます。拡張子での絞り込み、除外パターン、隠しファイルの包含、Markdown形式やClaude XML形式での出力、行番号の追加、ファイルへの出力に対応します。

## 目的・背景

- 複数ファイルの内容をLLM向けの単一プロンプトにまとめるツールです。投稿者は、プロジェクトをまとめてAIに読ませる用途を紹介しています。

## 依存関係

- READMEのインストール手順はpipでのインストールを案内しています。実行時依存パッケージの詳細は、提示されたREADME本文では確認できません。

## 実行条件

- Python環境でpipからインストールして利用します。READMEには対応OSや必要なPythonのバージョンの記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install files-to-prompt` でインストールします。
2. `files-to-prompt path/to/directory` のように、対象ファイルまたはディレクトリを指定します。
3. 必要に応じて `-e md`、`--ignore "*.log"`、`--cxml` などのオプションを加えます。

## 変更履歴

- 2026-12-26: 初回登録
