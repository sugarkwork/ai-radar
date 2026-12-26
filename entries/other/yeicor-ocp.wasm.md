---
name: "OCP.wasm"
genre: "other"
url: "https://github.com/yeicor/OCP.wasm"
repo: "yeicor/OCP.wasm"
license: "MIT"
stars: 56
language: "Python"
created: "2025-05-31"
updated: "2026-12-12"
forks: 7
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 349353
archived: false
flags: ["unverified"]
risk_notes: "READMEはブラウザーによって性能・サポートが異なると説明。全ブラウザーでの動作や実用性能は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132618544135450826"]
fetched_at: "2026-12-26T12:42:03.394107+00:00"
---

# OCP.wasm

## 出来ること

- build123dに必要な低レベル依存関係をブラウザーで使えるように移植し、Pyodide上でbuild123dのPythonスクリプトを実行できるようにする。READMEにはstable版とdevブランチの両方に対応するとあり、devではnanocctのWebAssemblyビルドを使う。

## 目的・背景

- build123dをブラウザー内で動かすための依存関係を提供する。READMEはコードをブラウザー内で実行する構成として説明している。

## 依存関係

- Pyodideが必要。stable版build123dではcadquery-ocpバインディング、devブランチではnanocctを使用する。dev向けnanocctは、対応するPyPIまたは上流GitHubリリースのwasm32 wheelがない場合、このリポジトリのreleaseに添付された固定wheelを使う。

## 実行条件

- Pyodide REPLでリポジトリ内のbuild123d/bootstrap.pyを実行し、その後build123dスクリプトを実行する。README記載のブラウザー内テスト実行は現時点でChromeのみ。性能とサポートはブラウザーによって異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pyodide REPLを開き、build123d/bootstrap.pyのコードを実行してから、通常どおりbuild123dスクリプトを実行する。

## 変更履歴

- 2026-12-26: 初回登録
