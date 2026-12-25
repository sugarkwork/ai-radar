---
name: "Understand Anything"
genre: "coding-agent"
url: "https://github.com/KnowifyLab/Understand-Anything"
repo: "KnowifyLab/Understand-Anything"
license: "MIT"
stars: 97635
forks: 8281
open_issues: 339
size_kb: 37746
language: "TypeScript"
created: "2026-03-15"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133309266337595735"]
fetched_at: "2026-12-25T17:43:17.475010+00:00"
---

# Understand Anything

## 出来ること

- コードベース内のファイル、関数、クラス、依存関係を解析し、探索・検索できる知識グラフを生成する。ダッシュボードでノードや関係を確認でき、ガイド付きツアー、変更影響の確認、コードベースへの質問なども提供するとREADMEに記載されている。

## 目的・背景

- 大規模なコードベースの構造や各部分のつながりを把握し、全体像を段階的に理解するためのツールとして説明されている。

## 依存関係

- README抜粋では個別の依存パッケージ一覧は確認できない。Claude Codeのプラグインとして案内され、ローカルモデルを使う場合は利用プラットフォーム側のモデルプロバイダー設定を変更する手順が案内されている。

## 実行条件

- READMEには初回の全体解析で大規模プロジェクトほど多くのトークンを消費する可能性があると記載されている。後続の解析は既定で差分処理となる。解析結果は通常`.ua/knowledge-graph.json`に保存される。

対応言語: 生成コンテンツの指定言語として英語（既定）、中国語、繁体字中国語、日本語、韓国語、ロシア語、ベトナム語をREADMEが列挙。（出典: https://github.com/KnowifyLab/Understand-Anything）
日本語対応: `--language ja`による知識グラフのノード説明、ダッシュボードUI、ガイド付きツアー説明の日本語生成に対応するとREADMEに記載。（出典: https://github.com/KnowifyLab/Understand-Anything）

## 最短手順

- Claude Codeで`/plugin marketplace add KnowifyLab/Understand-Anything`、続けて`/plugin install understand-anything`を実行して導入する。対象プロジェクトで`/understand`を実行して解析し、`/understand-dashboard`でダッシュボードを開く。生成言語は`/understand --language ja`などで指定できるとREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
