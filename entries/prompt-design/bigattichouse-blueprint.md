---
name: "BluePrint"
genre: "prompt-design"
url: "https://github.com/bigattichouse/BluePrint"
repo: "bigattichouse/BluePrint"
license: "GPL-3.0"
stars: 37
language: "Python"
created: "2025-05-15"
updated: "2026-11-10"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 17
size_kb: 686
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120381513028039024"]
fetched_at: "2026-12-01T14:17:40.497145+00:00"
---

# BluePrint

## 出来ること

- LLMとの対話で要件を明確にし、BluePrint記法の仕様を作成し、設計上の抜けやエッジケースを検討し、設計を検証するテスト記述を導出できます。準備ができた段階でコード生成にも使えます。OpenSCAD設計、電子回路、物理モデル、実験、データベース設計、セキュリティ要件などのプロンプトが含まれます。

## 目的・背景

- コードを書く前に人とLLMがソフトウェアの仕様を共同設計する、設計先行の開発を支援します。プロンプトは可能な範囲でSimplified Technical Englishに沿った文書作成を指示します。READMEはSTEを誤解を減らしレビューや翻訳を容易にするための制御言語として説明しています。

## 依存関係

- 基本要件はPython 3とGitです。用途別に、パラメータ掃引向けのrobust、回路シミュレーション向けのngspice、OpenSCAD用プロンプト向けのOpenSCADが必要になる場合があります。

## 実行条件

- プロンプトはClaude、ChatGPTなどの対応するLLMで利用できます。`blueprint`コマンドはインストール済みプロンプトとツールの一覧表示、表示、コピーなどを行います。インストール時には`~/.local/bin`をPATHに追加する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3とGitを用意し、`git clone https://github.com/bigattichouse/BluePrint`、`cd BluePrint`、`make install`を実行します。その後`blueprint`でプロンプトとツールを確認し、用途に応じて`blueprint show NAME`または`blueprint copy NAME`を使います。

## 変更履歴

- 2026-12-04: 初回登録
