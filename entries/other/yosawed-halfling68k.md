---
name: "Halfling68k"
genre: "other"
url: "https://github.com/YosAwed/halfling68k"
repo: "YosAwed/halfling68k"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 61
commit_cadence: "daily"
commits_90d: 61
size_kb: 1495
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「デバドラには対応していない」という制限は、添付READMEでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Awed_Urshy/status/2132627850272616699"]
fetched_at: "2026-12-26T11:58:51.817834+00:00"
---

# Halfling68k

## 出来ること

- X68000向けの小型OS。フロッピーディスクから起動し、FATファイルシステム上のファイル操作、Human68k互換DOSコールによるプログラム実行、シェルコマンド、バッチファイル実行を提供するとREADMEに記載されています。リリースアーカイブには起動可能なサンプル入りXDFイメージと、XDF作成ツールが含まれます。

## 目的・背景

- READMEでは、Halfling68kを標準OS Human68kの小型サブセットとして説明しています。

## 依存関係

- README記載のXDF作成ツール `mkxdf.py` の実行にはPython 3が必要です。ソースからビルドする場合はelf2x68kツールチェインが必要です。

## 実行条件

- README記載では、エミュレータのドライブ0に `halfling68k.xdf` をセットして起動できます。実機では2HDフロッピーディスクに書き込んで起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースアーカイブの `halfling68k.xdf` をエミュレータのドライブ0にセットして起動します。独自の起動用イメージを作る場合は、Python 3で `python3 ./mkxdf.py ディレクトリ 出力.xdf [--label ボリュームラベル]` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
