---
name: "deslop-please"
genre: "coding-agent"
url: "https://github.com/deterministic-machines/deslop-please"
repo: "deterministic-machines/deslop-please"
license: "MIT"
stars: 2121
language: "Rust"
created: "2026-11-22"
updated: "2026-12-17"
forks: 145
open_issues: 24
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 1141
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応言語・実行条件は同READMEの説明に基づく。独立した動作確認は行っていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2125298411939262875"]
fetched_at: "2026-12-28T05:37:45.877805+00:00"
---

# deslop-please

## 出来ること

- コードの構造を検査するリンター。READMEでは `module-cycle`、`tangle`、`field-leak`、`shallow-module`、`time-in-test` などの指摘例を説明している。`--lang` で対象言語を指定でき、テキスト・JSON・SARIF出力に対応する記述がある。

## 目的・背景

- READMEは「deep modules, narrow interfaces（深いモジュールと狭いインターフェース）」を設計方針として掲げ、『A Philosophy of Software Design』に言及している。

## 依存関係

- READMEは対応言語の解析にtree-sitter文法を使うと説明している。個別の依存パッケージ一覧は添付READMEに記載されていない。

## 実行条件

- README記載の対応言語は Rust、TypeScript、JavaScript、Go、Python、Swift、Java、Kotlin、C++。Bashのインストーラー、Cargo、Nixによる導入例がある。C++はソースルートまたはCMakeプロジェクト内での実行条件、対象拡張子、ヘッダーの探索範囲と初期対応範囲の制限がREADMEに記載されている。

対応言語: README記載の解析対象言語: Rust、TypeScript、JavaScript、Go、Python、Swift、Java、Kotlin、C++。（出典: https://github.com/deterministic-machines/deslop-please）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargoを使う場合は `cargo install deslop-please` で導入し、`deslop-please` を実行する。対象言語を指定する場合は `deslop-please --lang ts` のように実行する。

## 変更履歴

- 2026-12-28: 初回登録
