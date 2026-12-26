---
name: "Prediction Market Toolkits"
genre: "finance-quant"
url: "https://github.com/tarpboi/Prediction-Markets-Trading-Bot-Toolkits"
repo: "tarpboi/Prediction-Markets-Trading-Bot-Toolkits"
license: "MIT"
stars: 573
language: "Rust"
created: "2025-09-29"
updated: "2026-11-24"
forks: 151
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 13220
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、10戦略はPredict.funのライブ注文板に対するdry-run段階で、実注文は未実施、トラックレコードもない。dry-runの損益は配線確認用で、将来の成績を示すものではない。README記載の機能・安全策は作者の説明であり、独立した実機検証は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/F4rmr8/status/2132875078736158941"]
fetched_at: "2026-12-26T09:19:21.409537+00:00"
---

# Prediction Market Toolkits

## 出来ること

- READMEでは、共有エンジン上で10種類の予測市場戦略を動かす構成として説明されている。戦略にはコピー取引、短期BTCラウンドの裁定、クロスマーケット分析、指値による流動性提供、スポーツ注文、解決直前の市場、板の不均衡、マーケットメイク、複数ウォレットのシグナル追跡などが含まれる。作者の説明では、全戦略がPredict.funのライブ板に対するdry-run段階で、実注文の実績はない。

## 目的・背景

- READMEは、複数の予測市場に共通の実行エンジンとリスク管理層を使い、取引所ごとにアダプターを追加する設計を掲げている。掲載されている戦略の成績や優位性は実績として確認されておらず、READMEもdry-runの損益を予測として扱わないよう記載している。

## 依存関係

- READMEが明記する実装言語はRustで、ビルドにはCargoを使う。READMEにはRust 1.70+のバッジがある。事前ビルド済みアーカイブを使う場合はRustツールチェーン不要と説明されている。

## 実行条件

- README記載の事前ビルド版はLinux（x86_64 / aarch64）、macOS（Intel / Apple Silicon）、Windows向け。起動前に設定ファイルを用意し、例示コマンドではcopy-tradingを実行する。全ボットは既定でenable_trading: falseのdry-run設定と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リリースアーカイブを展開し、config.yaml.exampleをconfig.yamlへコピーしてから、`./polymarket-toolkits run copy-trading`を実行する。ソースから使う例は、リポジトリをcloneし、設定ファイルをコピーして`cargo run --release -- run copy-trading`を実行する手順。READMEはアーカイブのSHA256確認も案内している。

## 変更履歴

- 2026-12-26: 初回登録
