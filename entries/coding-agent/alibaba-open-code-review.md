---
name: "OpenCodeReview"
genre: "coding-agent"
url: "https://github.com/alibaba/open-code-review"
repo: "alibaba/open-code-review"
stars: 57514
forks: 4640
open_issues: 340
size_kb: 58586
language: "Go"
created: "2026-05-18"
updated: "2026-12-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/0xdierich/status/2127403914051928210"]
fetched_at: "2026-12-01T03:37:24.486108+00:00"
---

# OpenCodeReview

## 出来ること

- Git の差分を読み、変更ファイルを設定可能な LLM に送り、行単位のレビューコメントを生成する CLI です。エージェントはファイル全体の読み取りやコードベース検索、他の変更ファイルの確認ができると README にあります。`ocr scan` ではファイル全体もレビューできます。

## 目的・背景

- README は、汎用エージェントによるレビューで大きな変更の見落とし、指摘位置のずれ、品質の不安定さが起こるという問題意識を示し、決定的な処理とエージェントを組み合わせる設計を説明しています。ベンチマークの数値はプロジェクト側の報告です。

## 依存関係

- README に記載された前提条件は Git 2.41 以上です。LLM のモデルやエンドポイントの具体的な要件は、提示された README 抜粋では確認できません。

## 実行条件

- README には Windows、macOS、Linux 対応とあります。開始にはモデルのエンドポイント設定が必要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README の説明では、まず Git 2.41 以上を用意し、モデルのエンドポイントを設定して利用します。CLI のインストールや具体的な設定コマンドは、提示された README 抜粋では確認できません。

## 変更履歴

- 2026-12-04: 初回登録
