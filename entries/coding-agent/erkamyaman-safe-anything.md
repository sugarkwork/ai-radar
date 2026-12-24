---
name: "safe-anything"
genre: "coding-agent"
url: "https://github.com/erkamyaman/safe-anything"
repo: "erkamyaman/safe-anything"
license: "MIT"
stars: 1351
language: "Rust"
created: "2026-11-22"
updated: "2026-12-22"
forks: 186
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3535
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2133893819561017800"]
fetched_at: "2026-12-24T05:19:11.893573+00:00"
---

# safe-anything

## 出来ること

- 公式READMEでは、コードの脆弱性、秘密情報、モバイル・クラウド設定、ロックファイル内の依存関係、およびMCPサーバーやClaude Code、Codex、Cursor、Gemini、OpenCodeの設定・hooks・skillsを検査すると説明しています。検出項目にはSQL・コマンドインジェクション、XSS、秘密鍵やトークン、脆弱な依存関係、危険なエージェント設定などが含まれます。

## 目的・背景

- READMEは、コードやエージェント設定の問題を発見し、各検出結果に該当行・理由・修正方法を付けるツールとして紹介しています。これはREADMEに記載された機能説明であり、独立した性能評価ではありません。

## 依存関係

- 依存関係の検査にはOSV.devへの接続が必要です。READMEによると、`--offline`ではネットワークを使わず依存関係検査を省略します。Rustの`cargo install safe-anything`または`npx safe-anything .`による導入方法が示されています。

## 実行条件

- READMEはmacOS・Linux・Windows向けのネイティブバイナリを掲げています。スキャンが未完了の場合は終了コード2となり、OSV.devへの接続失敗、ロックファイルの読み取り制限、ファイルやフォルダーを読めない場合などを理由として報告すると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`cargo install safe-anything`または`npx safe-anything .`で導入し、対象フォルダーを`safe-anything .`でスキャンする方法です。JSON出力は`safe-anything . --json`、ネットワークなしの実行は`safe-anything . --offline`で指定します。

## 変更履歴

- 2026-12-24: 初回登録
