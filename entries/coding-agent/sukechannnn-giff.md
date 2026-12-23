---
name: "giff"
genre: "coding-agent"
url: "https://github.com/sukechannnn/giff"
repo: "sukechannnn/giff"
stars: 15
forks: 0
open_issues: 9
size_kb: 20028
language: "Go"
created: "2025-04-02"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 62
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135626949582307396"]
fetched_at: "2026-12-23T22:03:42.557004+00:00"
---

# giff

## 出来ること

- ターミナルで変更差分を表示し、`i` で行や選択範囲に質問・修正依頼を残せる。READMEによると、Claude Codeは `/giff` で待機し、コメントの下に回答する。`go` で定義・使用箇所をたどり、`pr` でPR差分、`ppr` でローカル変更を重ねた差分を表示する。ステージングやコミットは行わない。

## 目的・背景

- Claude Codeや利用者が編集するコードを読みながら、同じ画面で質問や修正依頼を行うためのレビュー用ツール。動作説明は作者のREADMEに基づく。

## 依存関係

- Claude Code連携にはClaude Codeとgiffのskillが必要。PR関連の `pr`、`ppr`、`b`、`o` はGitHub CLI（`gh`）を使用する。ソースからのビルドにはGoを使用する。

## 実行条件

- READMEが対応環境として挙げるのはmacOSとLinuxのamd64・arm64。Homebrew、go install、配布バイナリ、ソースビルドの導入方法がある。Ctrl+Iによる履歴移動にはTabと区別できる端末が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `brew install --cask sukechannnn/tap/giff` を実行する。
2. 対象リポジトリで `giff comment install-skill` を実行する。
3. 同じリポジトリのClaude Codeで `/giff` を実行する。
4. `giff` を起動し、差分の行で `i` を押して質問や修正依頼を入力する。
5. 回答への返信はコメントを開いて再度 `i` を押す。

## 変更履歴

- 2026-12-23: 初回登録
