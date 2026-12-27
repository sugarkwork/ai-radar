---
name: "The Hudson River Trading Bookbuilder Workshop"
genre: "finance-quant"
url: "https://github.com/hudson-trading/wwhrt-bookbuilder-workshop"
repo: "hudson-trading/wwhrt-bookbuilder-workshop"
license: "MIT"
stars: 46
language: "C++"
created: "2021-05-18"
updated: "2021-05-20"
forks: 15
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 47475
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:45:27.460090+00:00"
---

# The Hudson River Trading Bookbuilder Workshop

## 出来ること

- 注文の追加・削除・更新イベントを処理し、買いと売りの最良注文を問い合わせられる注文板データ構造を実装・最適化するC++ワークショップ。READMEには、処理時間の計測、イベントごとの結果検証、関数単位・行単位のプロファイル、GDBでのデバッグ用コマンドも記載されています。

## 目的・背景

- Hudson River TradingのCoreチームが取引インフラに使う低レベル技術の一例として、取引所の注文板を扱う課題を体験する教材です。暗号資産取引所から送られた実データのサンプルを使うとREADMEに説明があります。

## 依存関係

- README記載のUbuntu向け前提パッケージは git、wget、tar、gzip、cmake、build-essential、binutils、gdb、libunwind8 です。C++17コンパイラも必要です。

## 実行条件

- READMEではx86_64 Linux環境向けとされています。Ubuntuでは `sudo apt install git wget tar gzip cmake build-essential binutils gdb libunwind8` で前提パッケージを導入する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `make all` で最適化版・非最適化版をビルドします。`make check` はイベントごとの結果を検証し、`make measure` はデータ全体の処理時間を出力します。`make profile_functions` または `make profile_lines` で処理時間の多い関数・行を調べられます。README記載の手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-27: 初回登録
