---
name: "Halfling68k"
genre: "other"
url: "https://github.com/yunkya2/halfling68k"
repo: "yunkya2/halfling68k"
license: "unknown"
stars: 7
language: "C"
created: "2026-12-12"
updated: "2026-12-26"
forks: 1
open_issues: 0
commits_30d: 66
commit_cadence: "daily"
commits_90d: 66
size_kb: 1536
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス値はunknownですが、READMEにはMITライセンスと記載されています。ライセンスファイル本文は今回の確認資料に含まれていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yunkya2/status/2132830616215519658"]
fetched_at: "2026-12-26T08:44:57.056257+00:00"
---

# Halfling68k

## 出来ること

- X68000向けの小規模なHuman68k互換OS。フロッピーディスクから起動し、FATファイルシステム上のファイル操作、Human68k互換DOSコール（Fライン例外 `$FFxx`）によるプログラム実行を提供するとREADMEに記載されています。シェルではファイル操作、`.X`・`.R`プログラムの実行、バッチファイルの実行に対応すると説明されています。

## 目的・背景

- READMEでは、Human68kの小型サブセットであることを、名称「Halfling」の由来として説明しています。

## 依存関係

- 起動用XDFイメージ作成ツール `mkxdf.py` の実行にはPython 3が必要で、ツールチェインは不要とREADMEに記載されています。ソースからビルドする場合はelf2x68kツールチェインが必要です。

## 実行条件

- `halfling68k.xdf` をエミュレータのドライブ0に設定して起動するか、実機では2HDフロッピーディスクに書き込んで起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布アーカイブに含まれる `halfling68k.xdf` をエミュレータのドライブ0に設定して起動します。自分用のイメージを作る場合は、Python 3で `python3 ./mkxdf.py ディレクトリ 出力.xdf [--label ボリュームラベル]` を実行します。READMEによると、指定ディレクトリの内容がイメージのルートに入り、OS本体とブートセクタは自動で組み込まれます。

## 変更履歴

- 2026-12-26: 初回登録
