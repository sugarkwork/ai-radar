---
name: "E2B"
genre: "agent-framework"
url: "https://github.com/e2b-dev/E2B"
repo: "e2b-dev/E2B"
license: "Apache-2.0"
stars: 15263
language: "Python"
created: "2023-03-04"
updated: "2026-12-15"
forks: 1219
open_issues: 134
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 134706
archived: false
flags: ["unverified"]
risk_notes: "E2Bの実行にはアカウント登録とAPIキーが必要。READMEはクラウドでの隔離実行と説明しているが、隔離の安全性や実用上の効果は独立検証していない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/eng_khairallah1/status/2121703811492491709"]
fetched_at: "2026-12-16T07:52:01.610707+00:00"
---

# E2B

## 出来ること

- 公式READMEによると、AI生成コードをクラウド上の隔離サンドボックスで実行する基盤。JavaScript/TypeScriptまたはPython SDKからサンドボックスを起動し、コマンドを実行できる。Code Interpreter SDKではコード実行、Desktop SDKではマウス・キーボード・画面キャプチャなどのAPIを利用する。

## 目的・背景

- AI生成コードを隔離されたクラウドサンドボックスで実行するためのオープンソース基盤として説明されている。

## 依存関係

- JavaScript/TypeScriptはNode.jsパッケージ `e2b`、Pythonは `e2b` パッケージ。Code Interpreter機能には `@e2b/code-interpreter` または `e2b-code-interpreter`、Desktop機能には `@e2b/desktop` または `e2b-desktop` が必要。

## 実行条件

- E2Bアカウントを作成し、ダッシュボードからAPIキーを取得して `E2B_API_KEY` 環境変数に設定する。SDKの導入とサンドボックス利用にはネットワーク経由のE2Bクラウドが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JavaScript/TypeScript: `npm i e2b`。Python: `pip install e2b`。E2Bに登録してAPIキーを取得し、`E2B_API_KEY` に設定後、SDKで `Sandbox.create()` を呼び出し、`sandbox.commands.run('echo "Hello from E2B!"')` でコマンドを実行する。README掲載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-16: 初回登録
