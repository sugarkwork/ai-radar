---
name: "Tirith"
genre: "other"
url: "https://github.com/sheeki03/tirith"
repo: "sheeki03/tirith"
stars: 2802
forks: 109
open_issues: 31
size_kb: 43422
language: "Rust"
created: "2026-02-02"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 89
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133417014182232109"]
fetched_at: "2026-12-25T06:53:35.161734+00:00"
---

# Tirith

## 出来ること

- READMEによると、シェルコマンドや貼り付け内容、ファイルを検査し、ホモグラフURL、パイプ経由のシェル実行、Base64の復号と実行、認証情報の持ち出しなどを検出する。危険度や実行環境によって警告またはブロックする。

## 目的・背景

- 端末で表示されるUnicode文字や不可視文字による偽装、AIエージェントが実行するコマンドの危険なパターンを検査するためのCLI。READMEでは署名付き脅威情報データベースの利用を説明している。

## 依存関係

- READMEにはHomebrew、npm、Cargoなどの導入経路が記載されている。必須の外部依存関係の全体は取得済みREADMEからは確認できない。

## 実行条件

- 対話シェルの検査にはフックの読み込みと正常動作が必要。ブロックの挙動はシェルとモードに依存する。READMEにはzsh、bash、fishの初期化例があり、PowerShellのコマンドパターンも検出対象として挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHomebrew例では `brew install tirith` で導入する。zshのプロファイルに `eval "$(tirith init --shell zsh)"` を設定する。導入後は `tirith status` でフックの状態を確認し、`tirith doctor --verify-shell` でシェル内のブロック動作を確認する。設定変更の事前確認には `tirith setup recommended --scope user --shell zsh --dry-run` を使う。

## 変更履歴

- 2026-12-25: 初回登録
