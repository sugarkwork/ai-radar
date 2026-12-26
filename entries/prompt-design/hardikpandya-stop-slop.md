---
name: "Stop Slop"
genre: "prompt-design"
url: "https://github.com/hardikpandya/stop-slop"
repo: "hardikpandya/stop-slop"
license: "MIT"
stars: 19847
language: "unknown"
created: "2026-01-11"
updated: "2026-03-17"
forks: 1477
open_issues: 59
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 25
archived: false
flags: ["unverified"]
risk_notes: "「AIらしい表現を除去する」効果は作者の説明であり、独立した評価結果はREADMEにない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Venomz0_/status/2132528750667444449"]
fetched_at: "2026-12-26T17:14:05.423117+00:00"
---

# Stop Slop

## 出来ること

- 文章の定型的な言い回し、構成パターン、文単位の特徴を点検して修正するための指示一式を提供する。READMEには禁止表現や避ける構成の分類と、直接さ・リズム・読者への信頼・自然さ・密度を各1〜10点で評価し、35点未満なら改稿する基準が記載されている。これらは作者が説明する機能・基準で、効果の独立評価は示されていない。

## 目的・背景

- 作者は、AI文章に予測可能な語句・構成・リズムのパターンがあるとして、それらをLLMに検出・修正させるスキルとして公開している。

## 依存関係

- READMEには特定のソフトウェア依存関係の記載はない。Claude Code、Claude Projects、カスタム指示、APIのsystem promptで利用する方法が案内されている。

## 実行条件

- Claude Codeではフォルダをスキルとして追加する。Claude ProjectsではSKILL.mdと参照ファイルをプロジェクト知識にアップロードする。カスタム指示ではSKILL.mdの中核ルールをコピーし、API利用ではSKILL.mdをsystem promptに含め、参照ファイルを必要に応じて読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用する環境に合わせて、Claude Codeへフォルダをスキルとして追加するか、Claude ProjectsへSKILL.mdと参照ファイルをアップロードする。別のLLMでは中核ルールをカスタム指示へコピーするか、APIのsystem promptにSKILL.mdを含める。

## 変更履歴

- 2026-12-26: 初回登録
