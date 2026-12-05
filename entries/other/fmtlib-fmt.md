---
name: "{fmt}"
genre: "other"
url: "https://github.com/fmtlib/fmt"
repo: "fmtlib/fmt"
license: "MIT"
stars: 25967
language: "C++"
created: "2012-12-07"
updated: "2026-11-24"
forks: 3115
open_issues: 15
commits_30d: 51
commit_cadence: "daily"
commits_90d: 100
size_kb: 17847
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119968282245529902"]
fetched_at: "2026-11-26T13:19:29.414974+00:00"
---

# {fmt}

> 出典の確認日時: 2026-11-26 13:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- C stdioやC++ iostreamsの代替となる書式化ライブラリ。位置指定引数を使った文字列整形、C++20 std::formatとC++23 std::printの実装、printf互換API、ユーザー定義型の書式化、ファイル出力、色やスタイル付き表示などを提供するとREADMEに記載されています。READMEは高速性や型安全性も説明していますが、速度比較は測定環境・方法に依存します。

## 目的・背景

- C/C++プログラムでの書式化と出力を、簡潔で移植性のあるAPIで行うためのライブラリです。READMEではC stdioやC++ iostreamsの代替と説明しています。

## 依存関係

- READMEによると外部依存はありません。

## 実行条件

- C++ライブラリです。READMEは古いコンパイラを含む移植性を掲げていますが、具体的な最低コンパイラ版やプラットフォーム条件はこの資料では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`#include <fmt/core.h>`を追加し、`fmt::print("Hello, world!\n");`で標準出力へ表示します。文字列整形は`fmt::format("The answer is {}.", 42)`のように呼び出します。

## 変更履歴

- 2026-12-05: 初回登録
