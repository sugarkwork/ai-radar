---
name: "PartCAD"
genre: "other"
url: "https://github.com/partcad/partcad"
repo: "partcad/partcad"
license: "Apache-2.0"
stars: 592
language: "Python"
created: "2023-08-17"
updated: "2026-12-13"
forks: 52
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 42674
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/dextune/status/2121430668483936483"]
fetched_at: "2026-12-13T08:19:06.965803+00:00"
---

# PartCAD

## 出来ること

- 公式READMEによると、`partcad.yaml`で部品、アセンブリ、材料、要件を宣言したGitリポジトリをパッケージとして扱い、設計のレンダリング、テスト、シミュレーション、解析、文書化を行う。部品表、調達情報、組立手順書を同じソースから生成できる。入出力形式や解析・シミュレーション機能には対応状況の差があり、詳細はREADME記載の対応形式・機能一覧を参照。AI向けにはAgent Skills、MCPサーバーが記載されている。

## 目的・背景

- READMEは、製造可能な製品の仕様を、人・CI・AIが読んで変更・検証できる形でGit上に保ち、CADツールや製造業者間で扱えるようにすることを目的として説明している。これはプロジェクト自身の説明。

## 依存関係

- READMEには複数の導入経路が記載されている。Python環境では`pip install -U partcad`、Dockerでは`ghcr.io/partcad/partcad`を利用する例がある。依存パッケージの網羅的な一覧や各機能の依存条件は、このREADMEの記載だけでは特定できない。

## 実行条件

- READMEに記載された基本例は、`pc init`で現在のディレクトリにパッケージを作成し、`pc render my_part`でレンダリング、`pc qual test`でテスト、`pc instructions my_assembly`で組立手順書を生成するもの。導入先としてPython、VS Code、Claude Code、Gemini CLI、Docker等が案内されている。OS別の詳細条件はInstallation資料を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、Python環境なら`pip install -U partcad`で導入し、`pc init`でパッケージを作成する。続けて`pc render my_part`で部品をレンダリングし、`pc qual test`でテスト、アセンブリがある場合は`pc instructions my_assembly`でPDFまたはHTMLの組立手順書を生成する。手順はREADMEに記載されたもので、ここでは実行・再現を確認していない。

## 変更履歴

- 2026-12-13: 初回登録
