---
name: "Understand Anything"
genre: "coding-agent"
url: "https://github.com/Egonex-AI/Understand-Anything"
repo: "Egonex-AI/Understand-Anything"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は配布者の説明であり、独立した動作確認ではない。"
stars: 94996
forks: 8085
open_issues: 385
size_kb: 35722
language: "TypeScript"
created: "2026-03-15"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 51
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120307498863464708"]
fetched_at: "2026-11-30T19:15:00.223255+00:00"
---

# Understand Anything

## 出来ること

- コードベースを解析してファイル・関数・クラス・依存関係をノードとする知識グラフを作成し、ダッシュボードで検索・探索できます。READMEでは、ドメイン表示、ガイド付きツアー、意味検索、変更の影響分析、ナレッジベース解析なども説明されています。

## 目的・背景

- 新しいチームの大規模コードベースを把握しやすくする目的で、コード構造やビジネスロジックをグラフとして見渡せるようにするツールです。機能・効果の説明はREADMEに記載された配布者の説明です。

## 依存関係

- 初回の解析はコードベース全体を対象にし、READMEは大規模プロジェクトで多くのトークンを消費する可能性があると説明しています。ローカルモデルを使う場合は、利用するプラットフォームでローカルモデルプロバイダーを設定します。

## 実行条件

- READMEはClaude Codeプラグインとしての導入手順を示し、Claude Code、Devin、Codex、Cursor、Copilot、Gemini CLIなどへの対応を掲げています。初回解析ではモデルのトークンを消費する場合があります。

対応言語: 知識グラフの説明文、ダッシュボードUI、ガイド付きツアーの出力言語として en（既定）、zh、zh-TW、ja、ko、ru、vi が記載されている。（出典: https://github.com/Egonex-AI/Understand-Anything）
日本語対応: `--language ja` を指定すると、日本語で知識グラフの説明文、ダッシュボードUI、ガイド付きツアーを生成する対応がREADMEに記載されている。（出典: https://github.com/Egonex-AI/Understand-Anything）

## 最短手順

- Claude Codeで `/plugin marketplace add Egonex-AI/Understand-Anything`、続けて `/plugin install understand-anything` を実行し、対象プロジェクトで `/understand` を実行します。解析後は `/understand-dashboard` でダッシュボードを開きます。日本語などの出力言語は `/understand --language ja` のように指定できます。

## 変更履歴

- 2026-12-04: 初回登録
