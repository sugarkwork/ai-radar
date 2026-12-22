---
name: "ast-grep (sg)"
genre: "other"
url: "https://github.com/ast-grep/ast-grep"
repo: "ast-grep/ast-grep"
license: "MIT"
stars: 17169
language: "Rust"
created: "2022-07-01"
updated: "2026-12-21"
forks: 553
open_issues: 52
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 11101
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2135399966239604831"]
fetched_at: "2026-12-22T20:41:41.762561+00:00"
---

# ast-grep (sg)

## 出来ること

- 公式READMEによると、ast-grepは抽象構文木（AST）を使ったコードの構造検索、lint、書き換えを行うCLIツールです。パターンに通常のコードに近い記法を使い、`$MATCH`のような大文字のワイルドカードでASTノードにマッチできます。READMEは、YAML設定によるlintルールやコード変更の作成、複数コアの利用も機能として説明しています。これらは公式READMEの説明であり、この候補情報では実機検証していません。

## 目的・背景

- READMEでは、構文構造を使う検索・置換によって軽量な静的解析や大規模なコード操作を行えること、ライブラリの破壊的変更への移行やチーム独自のコード規約の適用などを用途として挙げています。

## 依存関係

- npm経由のインストールにはNode.js 20以降が必要とREADMEに記載されています。ほかの導入方法について、READMEに記載のない依存条件は不明です。

## 実行条件

- READMEにはnpm、pip、Cargo、Homebrewなど複数の導入方法が記載されています。npmの場合はNode.js 20以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、npmでCLIを導入します。

```bash
npm install --global @ast-grep/cli
```

TypeScriptコードの`$A && $A()`を`$A?.()`へ書き換える例です。

```bash
ast-grep -p '$A && $A()' -l ts -r '$A?.()'
```

コマンド例は公式READMEに記載された手順で、実行結果は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
