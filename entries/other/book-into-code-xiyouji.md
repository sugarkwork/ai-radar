---
name: "用 Rust 重写《西游记》"
genre: "other"
url: "https://github.com/book-into-code/xiyouji"
repo: "book-into-code/xiyouji"
stars: 72
forks: 6
open_issues: 1
size_kb: 2682
language: "Rust"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 29
commits_90d: 29
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135265430969417894"]
fetched_at: "2026-12-22T08:41:59.493630+00:00"
---

# 用 Rust 重写《西游记》

## 出来ること

- READMEによると、『西游记』全百回の場面とイベントをRustで記述し、人物の状態、法術、宝物の所有、因果関係などをイベント実行時に検査する構成です。作者は、イベントを省略・変更して後続で最初に起きる衝突を試演できると説明しています。READMEには、オンライン・オフライン閲覧器、単一HTML、EPUB、テキストの生成方法も掲載されています。これらはREADME記載の機能説明で、独立した動作検証ではありません。

## 目的・背景

- READMEでは、物語の各場面に読者向けの文章とRustイベントを併記し、「事件が起きた後、次の場面で何が可能か」を状態として記録・検査するDSLとして説明しています。自然言語の本文から物語を自動判定するものではなく、作者がイベントとして明示した事実を検査する、と記載されています。

## 依存関係

- READMEによると、Rust標準ライブラリを使い、小说・コマンドライン・閲覧器・グラフに第三者依存はありません。

## 実行条件

- README記載の条件はRust 1.85以上とCargoです。作者はクローン後にオフライン実行できると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順例：
```sh
git clone https://github.com/book-into-code/xiyouji.git
cd xiyouji
cargo run --offline -- verify
cargo run --offline -- omit 27.5.3
cargo run --offline --quiet -- html > xiyouji.html
cargo run --offline --quiet -- epub > xiyouji.epub
```
`omit`は回・幕・指令番号を指定する試演コマンドとして説明されています。コマンドの実行結果は独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
