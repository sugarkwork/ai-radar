---
name: "OpenTick"
genre: "finance-quant"
url: "https://github.com/RitOnchain/opentick"
repo: "RitOnchain/opentick"
license: "MIT"
stars: 1287
language: "HTML"
created: "2026-12-19"
updated: "2026-12-20"
forks: 183
open_issues: 6
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 683
archived: false
flags: ["unverified"]
risk_notes: "README記載のビルド手順、性能値、機能、安全性は独立検証していません。ネイティブ版の市場データは組み込みの再現可能な生成データで、実取引ではなくシミュレーション取引です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134874251488280706"]
fetched_at: "2026-12-22T07:47:49.564822+00:00"
---

# OpenTick

## 出来ること

- 公式READMEは、8種類の時間足、8種類の指標、11種類の描画ツール、価格アラート、バーリプレイ、板情報、ペーパートレードを機能として挙げています。ペーパートレードには指値・逆指値などの注文、損切り・利確、手数料、証拠金が含まれると説明されています。ネイティブ版は組み込みの生成データを使い、オフラインで動作するとREADMEにあります。

## 目的・背景

- READMEは、軽量でセルフホスト可能なTradingView代替を目的として説明しています。端末UIとチャートエンジンを含むHTMLが約130 KB、4市場の30日分データが約8 MBのメモリ、実行時依存関係が0という数値、および作者のx86-64 Linux環境でRattleビルドがRustより約10倍速かったという報告を掲載しています。これらの数値や性能は独立検証されていません。

## 依存関係

- READMEによると、ネイティブ版のビルドにはRattle、Bazelisk（`bazel`として利用）、rustup、gcc、AVX2対応CPUが必要です。Rattleコンパイラの初回ブートストラップには32 GiBメモリと4〜6時間、その後のビルドには16 GiBが必要と記載されています。実行時依存関係はないとの説明です。

## 実行条件

- READMEが示すネイティブ版の対象はx86-64 Linuxです。Rattle自体もx86-64 Linuxのみで動作すると説明されています。ブラウザデモは別途JavaScriptポートで動作し、Binanceの公開市場データに接続すると記載されています。ネイティブ版の市場データは生成データで、実取引機能ではなくペーパートレードです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのネイティブ版手順は、OpenTickと同じ親ディレクトリにRattleをcloneし、`(cd rattle/antt && rustup target add x86_64-unknown-linux-musl)`、`(cd rattle/rattle && ./bootstrap.sh)`を一度実行してから、OpenTickをcloneして`cd opentick`、`bazel run //crates/server:opentick`を実行するものです。README記載の環境要件を満たす必要があります。手順の実行・再現性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
