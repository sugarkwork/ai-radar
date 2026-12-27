---
name: "jscodeshift"
genre: "coding-agent"
url: "https://github.com/meta/jscodeshift"
repo: "meta/jscodeshift"
license: "MIT"
stars: 10059
language: "JavaScript"
created: "2015-03-07"
updated: "2026-12-21"
forks: 505
open_issues: 170
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 12
size_kb: 3029
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xChaseTM/status/2124999022666543477"]
fetched_at: "2026-12-27T18:50:18.797186+00:00"
---

# jscodeshift

## 出来ること

- JavaScriptまたはTypeScriptの複数ファイルにcodemodを適用する。変換ランナーと、元コードのスタイルをできるだけ保つことを目指すrecastのラッパーを提供する。

## 目的・背景

- 複数ファイルに対して変換処理を実行し、変換結果の概要を集計するためのツール。

## 依存関係

- READMEではnpmからのインストール手順を案内している。追加依存関係や対応Node.js版は添付READMEに記載がない。

## 実行条件

- README記載のインストール方法は `npm install -g jscodeshift`。CLIで対象パスと変換モジュールを指定して実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmでインストールし、変換モジュールを用意して `jscodeshift -t transform.js 対象パス` を実行する。CLIにはdry run、対象拡張子、parser、並列数などのオプションがある。

## 変更履歴

- 2026-12-27: 初回登録
