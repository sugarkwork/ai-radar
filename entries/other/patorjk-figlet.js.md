---
name: "figlet.js"
genre: "other"
url: "https://github.com/patorjk/figlet.js"
repo: "patorjk/figlet.js"
license: "MIT"
stars: 3056
language: "JavaScript"
created: "2012-06-05"
updated: "2026-12-23"
forks: 191
open_issues: 5
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 33
size_kb: 4981
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136696777529295279"]
fetched_at: "2026-12-26T10:01:44.795294+00:00"
---

# figlet.js

## 出来ること

- FIGfont仕様に沿って、入力文字列をASCIIアートに変換する。フォント、水平・垂直レイアウト、出力幅、幅制限時の空白位置での改行を指定できる。

## 目的・背景

- READMEによると、FIGfont仕様の完全な実装を目指しており、ブラウザーとNode.jsで動作する。作者は、TAAGアプリを動かすためにこのプロジェクトを書いたと説明している。

## 依存関係

- READMEに明記された依存関係は確認できない。

## 実行条件

- Node.jsではnpmで`figlet`をインストールして利用する。READMEにはブラウザーでも動作するとある。対応するNode.jsの版など、具体的な実行条件はREADME抜粋に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsで`npm install figlet`を実行し、`import figlet from "figlet"`で読み込む。`await figlet.text("Hello World!!")`でASCIIアートを生成できる。

## 変更履歴

- 2026-12-26: 初回登録
