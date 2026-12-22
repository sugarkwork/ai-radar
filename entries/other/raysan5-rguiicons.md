---
name: "rGuiIcons"
genre: "other"
url: "https://github.com/raysan5/rguiicons"
repo: "raysan5/rguiicons"
stars: 68
forks: 12
open_issues: 0
size_kb: 1662
language: "C"
created: "2019-09-01"
updated: "2026-11-11"
archived: false
license: "Zlib"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122200491883192822"]
fetched_at: "2026-12-21T14:52:44.517832+00:00"
---

# rGuiIcons

## 出来ること

- アイコンの編集と複数サイズでのプレビュー、切り取り・コピー・貼り付け、操作の取り消し・やり直しが可能。アイコンセットを.rgiで保存・読み込みでき、.hまたは白黒PNGに書き出せる。コマンドラインによる一括変換もREADMEに記載されている。

## 目的・背景

- rayguiベースのツールで使用するアイコンをカスタマイズするためのエディター。READMEではrGuiIcons 4.0をraygui 5.0と組み合わせることを想定している。

## 依存関係

- READMEは単一ファイルで依存関係なしと説明している。ソースからのビルドに必要な依存関係は添付READMEでは不明。

## 実行条件

- 無料のWebAssemblyオンライン版と、Windows・Linux向けスタンドアロン版が案内されている。ソースはzlib/libpngライセンス、スタンドアロン版はフリーウェアと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アイコンパネルから対象を選ぶ。
2. 右側のパネルでピクセルを編集する。
3. 次のアイコンを選ぶか、個別アイコンまたはセットを書き出す。
4. .rgiをrayguiで読み込む場合はGuiLoadIcons()を使う。.hを組み込む場合はREADMEの例に従い、RAYGUI_IMPLEMENTATIONとRAYGUI_CUSTOM_ICONSを定義し、gui_iconset.hとraygui.hをインクルードする。
5. スタンドアロン版の一括変換の使い方は `rguiicons.exe --help` で確認する。

## 変更履歴

- 2026-12-22: 初回登録
