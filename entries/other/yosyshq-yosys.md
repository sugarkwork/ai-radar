---
name: "Yosys"
genre: "other"
url: "https://github.com/YosysHQ/yosys"
repo: "YosysHQ/yosys"
license: "ISC"
stars: 5033
language: "C++"
created: "2013-01-05"
updated: "2026-12-31"
forks: 1253
open_issues: 658
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 44742
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139007588524269746"]
fetched_at: "2027-01-01T20:38:49.719285+00:00"
---

# Yosys

## 出来ること

- RTL合成フレームワーク。公式READMEによるとVerilog-2005を広くサポートし、IEEE 1800-2017または1800-2023の合成可能なサブセットを扱うSystemVerilog対応も提供する。合成パスを組み合わせたスクリプト実行や、追加パスによる拡張が可能。READMEには`read -sv`、`hierarchy`、`proc; opt`、`techmap; opt`、`write_verilog`を使う例がある。

## 目的・背景

- 投稿者は、YosysをAIが生成したVerilogの論理合成に利用できるオープンソースツールとして紹介している。AIによる設計自動化の効果は投稿者の説明であり、READMEはAI連携の実証を示していない。

## 依存関係

- ソースビルドのUbuntu Linux 22.04 LTS向け例では、gawk、git、make、python3、lld、bison、clang、flex、libffi-dev、libfl-dev、libreadline-dev、pkg-config、tcl-dev、zlib1g-dev、graphviz、xdot、gtkwaveを挙げている。配布済みOSS CAD Suiteには必要な依存関係や関連ツールが含まれるとREADMEに記載。

## 実行条件

- READMEにはUbuntu Linux 22.04 LTSでのソースビルド例と、Linuxディストリビューションのパッケージ、OSS CAD Suiteの利用案内がある。ほかのプラットフォームのビルド手順は公式ドキュメントを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`git clone --recurse-submodules https://github.com/YosysHQ/yosys.git`で取得し、`cd yosys`、`cmake --preset default`、`cmake --build build --parallel $(nproc)`でビルドする。簡単な合成例はYosysシェルで`read -sv tests/simple/fiedler-cooley.v`、`hierarchy -top up3down5`、`proc; opt`、`techmap; opt`、`write_verilog synth.v`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
