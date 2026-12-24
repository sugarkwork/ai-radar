---
name: "Materializr"
genre: "other"
url: "https://github.com/materializr-cad/materializr"
repo: "materializr-cad/materializr"
license: "GPL-3.0"
stars: 477
language: "C++"
created: "2026-05-27"
updated: "2026-12-24"
forks: 56
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20908
archived: false
flags: ["unverified"]
risk_notes: "投稿本文の「Mac」には条件がある。READMEによるとmacOS版はApple Silicon（M1以降）専用で、macOS 15以降が必要。ソフトウェアは若く、未発見の不具合があり得ると作者が明記している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123129112101274001"]
fetched_at: "2026-12-24T07:18:02.817488+00:00"
---

# Materializr

## 出来ること

- 制約付きスケッチからソリッドを作成し、押し出し、回転、ロフト、ブーリアン、フィレット、面取り、シェル、パターンなどを編集できる。ねじ山の作成や、スケッチの平面・曲面への刻印／エンボスにも対応するとREADMEに記載。STEP、IGES、BREP、STL、glTF、OBJ、3MF、SVG、DXFなどの入出力に対応し、独自形式`.mzr`はボディ、スケッチ、編集履歴を保存する。

## 目的・背景

- 作者は、サブスクリプションやアカウントを前提とせず、初心者向けツールと高機能CADの中間を目指すパラメトリックソリッドモデラーと説明している。ソフトウェアは開発初期で、粗さや未発見の不具合があり得るとの注意もある。

## 依存関係

- READMEは幾何カーネルにOpenCASCADEを使用すると記載。ソースからのビルド条件や依存パッケージの詳細は、添付READMEの確認範囲では記載を確認できない。

## 実行条件

- README記載の配布対象はLinux（x86_64／aarch64）、Windows、iPad、Android、macOS（Apple Silicon）。Linux AppImageはglibc 2.38以降が必要。macOS版はM1以降かつmacOS 15以降。Androidはarm64-v8aで、タブレット推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownload欄から利用環境に合う最新リリースを選ぶ。LinuxはAppImageに実行権限を付けて起動、Windowsはインストーラーを実行するかポータブルZIPを展開して`materializr.exe`を起動する。iPadとAndroidは各ストア等から導入する。

## 変更履歴

- 2026-12-24: 初回登録
