---
name: "Hardcaml"
genre: "other"
url: "https://github.com/janestreet/hardcaml"
flags: ["unverified"]
risk_notes: "対応OS、必要なOCaml・opamのバージョン、FPGA向け合成に必要なツールとその条件は、添付READMEでは確認できない。"
repo: "janestreet/hardcaml"
stars: 1275
forks: 82
open_issues: 13
size_kb: 2311
language: "OCaml"
created: "2018-05-23"
updated: "2026-11-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Jackmudr/status/2137029951027290573"]
fetched_at: "2026-12-29T05:47:23.955412+00:00"
---

# Hardcaml

## 出来ること

- OCamlで回路を設計・シミュレーションし、階層構造を含むVerilogまたはVHDLに変換できる。回路の変換・解析や、新しいバックエンドのためのモジュールも作成できる。

## 目的・背景

- FPGAを含むハードウェアの設計と検証をOCamlで行うためのライブラリ。READMEは、高階関数やfunctorによるパラメータ化と再利用を設計上の特徴として説明している。

## 依存関係

- READMEの導入例では、opamでhardcaml、ppx_hardcaml、hardcaml_wavetermをインストールする。波形表示の例にはHardcaml_wavetermを使用する。

## 実行条件

- OCamlを用いるライブラリで、READMEのインストール手順はopamを使う。対応OSや各ツールの必要バージョンは添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`opam install hardcaml ppx_hardcaml hardcaml_waveterm`を実行する。続いてREADMEのシミュレーションと波形表示の例、およびリンクされたマニュアルを参照する。

## 変更履歴

- 2026-12-29: 初回登録
