---
name: "cadmpeg"
genre: "other"
url: "https://github.com/cadmpeg/cadmpeg"
repo: "cadmpeg/cadmpeg"
license: "Apache-2.0"
stars: 391
language: "Rust"
created: "2026-07-10"
updated: "2026-12-08"
forks: 76
open_issues: 232
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 324840
archived: false
flags: ["unverified"]
risk_notes: "README掲載の機能・手順・形式別対応度は公式リポジトリの記載に基づくもので、実用性と再現性は未確認。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/dextune/status/2120984988908982670"]
fetched_at: "2026-12-08T13:55:24.485687+00:00"
---

# cadmpeg

## 出来ること

- 公式READMEは、CLIとRustライブラリとしてCADファイルの検査・計測・変換を行うツールと説明している。例として、`inspect`による形式・方言とファイル単位の対応状況の確認、Fusion 360ファイルからSTEPへの変換、STEPの単一面または円筒面の計測、2ファイル間の形状比較を掲載している。形式ごとに対応レベルと書き出し可否が異なる。

## 目的・背景

- READMEによると、ネイティブCAD形式はプロプライエタリで仕様公開が限られる。cadmpegは、合法的に保有するCADファイルと公開仕様を用いてRustで独立したデコーダーとライターを実装する方針としている。ベンダーSDK、逆コンパイル済みバイナリ、機密資料は禁止と記載されている。

## 依存関係

- READMEに明示されたソースビルド条件はRust 1.88以降。その他の依存関係はREADMEから確認できない。

## 実行条件

- README記載の導入方法は、macOSのHomebrew、macOS/Linuxのシェルインストーラー、WindowsのPowerShellインストーラー、またはRust 1.88以降を使ったソースビルド。実行例はCLIの`cadmpeg`コマンドを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`cadmpeg inspect part.sldprt`でファイルを検査し、`cadmpeg convert part.f3d -o part.step`でSTEPへ変換する。面の計測は`cadmpeg measure part.step --face face#46`、2ファイルの形状比較は`cadmpeg diff part.f3d part.step --geometry`。これらは公式READMEに記載された手順で、独立した実行確認はしていない。

## 変更履歴

- 2026-12-08: 初回登録
