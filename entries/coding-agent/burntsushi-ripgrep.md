---
name: "ripgrep"
genre: "coding-agent"
url: "https://github.com/BurntSushi/ripgrep"
repo: "BurntSushi/ripgrep"
license: "Unlicense"
stars: 71280
language: "Rust"
created: "2016-03-11"
updated: "2026-11-24"
forks: 3131
open_issues: 114
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 94
size_kb: 6007
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135399966239604831"]
fetched_at: "2026-12-22T20:40:57.123064+00:00"
---

# ripgrep

## 出来ること

- カレントディレクトリ以下を正規表現で再帰検索する。既定で `.gitignore` 等の除外ルールに従い、隠しファイル・ディレクトリとバイナリファイルを検索対象から外す。検索対象のファイル種別を指定でき、Unicode検索や複数のテキストエンコーディングにも対応する。

## 目的・背景

- コードベース内の文字列やパターンを検索する用途のコマンドラインツール。README掲載の速度比較は、記載された特定のデータと環境・コマンドでの例であり、任意のプロジェクトで同じ速度になることを示すものではない。

## 依存関係

- README抜粋に必須の実行時依存関係の記載はない。PCRE2正規表現エンジンはオプションとして説明されている。

## 実行条件

- Windows、macOS、Linuxをサポートし、各リリースにバイナリ配布があるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストール後、対象プロジェクトのディレクトリで `rg '検索パターン'` を実行する。例: `rg -n -w '[A-Z]+_SUSPEND'`。既定で無視・隠し・バイナリのフィルタリングを無効にする場合は `rg -uuu` を使う。

## 変更履歴

- 2026-12-22: 初回登録
