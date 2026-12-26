---
name: "ImplicitCAD"
genre: "other"
url: "https://github.com/Haskell-Things/ImplicitCAD"
repo: "Haskell-Things/ImplicitCAD"
license: "AGPL-3.0"
stars: 1617
language: "JavaScript"
created: "2011-10-21"
updated: "2026-11-03"
forks: 148
open_issues: 86
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9362
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるOBJ出力とshell機能は添付READMEで確認できません。READMEは通常のOpenSCADコードが概ね動作すると説明していますが、個々のファイルとの互換性は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132708710476894681"]
fetched_at: "2026-12-26T10:44:47.858598+00:00"
---

# ImplicitCAD

## 出来ること

- Haskellで実装されたプログラム式CAD。READMEでは、CSGによる形状構築、丸めた結合、OpenSCAD構文を扱うextopenscad、Haskell APIを紹介しています。例ではSVGとSTLへの出力、押し出し、ねじり押し出し、ループや関数の利用を示しています。READMEは通常のOpenSCADコードは概ね動作すると説明しています。

## 目的・背景

- 形状をコードで記述し、オブジェクトの再利用、反復作業の自動化、パラメトリックな設計、バージョン管理などのソフトウェア開発手法を使うことを目的としています。READMEはプロジェクトを開発中と説明しています。

## 依存関係

- READMEの導入手順ではGHCとcabalを用意します。開発版の導入では、依存関係をcabalでインストールする手順も記載されています。

## 実行条件

- READMEはDebian/Ubuntu、Arch Linux、Red Hat/Fedora、macOS、WindowsなどでGHCとcabalを導入する案内を掲載しています。最新リリースは`cabal install implicit`、開発版はリポジトリを取得して依存関係を導入する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GHCとcabalを導入し、README記載の最新リリース手順で`cabal update`の後に`cabal install implicit`を実行します。OpenSCAD互換の例は`.scad`または`.escad`として保存し、READMEの例では`extopenscad example1.scad`を実行してSVGを出力します。

## 変更履歴

- 2026-12-26: 初回登録
