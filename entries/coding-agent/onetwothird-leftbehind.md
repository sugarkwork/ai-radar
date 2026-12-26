---
name: "leftbehind"
genre: "coding-agent"
url: "https://github.com/onetwothird/leftbehind"
repo: "onetwothird/leftbehind"
license: "MIT"
stars: 8
language: "Rust"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 84
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/type_og3/status/2136748996500631860"]
fetched_at: "2026-12-26T10:04:06.425316+00:00"
---

# leftbehind

## 出来ること

- コマンド実行前後のシステム状態を比較し、確認対象にあるグローバルパッケージ、設定ファイル、MCPサーバー、起動項目、バックグラウンドサービスなどの変化を表示します。分かる場合は元に戻すコマンドも提示しますが、自動実行はしません。

## 目的・背景

- Gitの差分では見えにくい、リポジトリ外のパッケージや設定、起動項目、実行中プログラムなど、作業中にパソコンへ残る変化を確認するためのツールです。確認範囲はREADME記載の項目に限られ、空のレシートでも変更がなかった証明にはなりません。

## 依存関係

- READMEはRust製の単体プログラムで、追加インストール不要と説明しています。ソースから導入する場合はRust 1.88以降が必要です。

## 実行条件

- Windows、macOS、Linuxに対応するとREADMEに記載されています。配布ファイルはコード署名されておらず、初回起動時にOSから確認を求められる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PATHの通った場所に配布プログラムを置き、確認したいコマンドの前に `leftbehind run --` を付けて実行します。例: `leftbehind run -- claude`。Claude Codeの各セッションでレシートを作るには `leftbehind install-hook` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
