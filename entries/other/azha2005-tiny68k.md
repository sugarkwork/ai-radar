---
name: "tiny68k: TINY 2.1 on an Amiga 500"
genre: "other"
url: "https://github.com/azha2005/tiny68k"
repo: "azha2005/tiny68k"
license: "unknown"
stars: 5
language: "C"
created: "2026-11-16"
updated: "2026-11-21"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 75613
archived: false
flags: ["unverified"]
risk_notes: "TINY 2.1にライセンスファイルがなく、元のソースとTINY.BINはこのリポジトリに含まれない。利用条件と元ファイルの入手条件は不明。README記載の実機・エミュレーターでの実行および検証結果は作者の報告。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122951690584224010"]
fetched_at: "2026-12-23T18:25:57.404985+00:00"
---

# tiny68k: TINY 2.1 on an Amiga 500

## 出来ること

- TINY 2.1を、FPUのない7.09 MHz Motorola 68000上で整数演算により動かす移植。元モデルは367,000パラメータの文字単位Transformerで、質問への回答を1文字ずつ生成する。READMEによると、TINY.Cとのgreedy回答一致は44問中44問。作者報告の実機A500での生成時間は、画面消灯時の「Lima.」が35.8秒、画面表示時の「I am a tiny neural network.」が67.4秒。

## 目的・背景

- 元のTINY 2.1はDOS/Turbo C向けで浮動小数点を使うモデル。tiny68kはこれを標準Amiga 500とKickstart 1.2向けに移植し、重みを保持しつつ整数演算で実行する。READMEには、教師強制で772出力位置のargmax一致が772/772、元のTINY.Cとのgreedy回答一致が44/44と記載されている。これらは作者がREADMEで報告した検証結果。

## 依存関係

- ビルド手順ではPython、vbcc（Amiga向けに`+kick13`を指定）、vasmを使用する。元モデルの`TINY.C`、`TINY.BIN`、`README.TXT`はリポジトリに含まれず、上流のTINY 2.1リポジトリから`orig/`へコピーするよう案内されている。

## 実行条件

- 対象はFPUなしの7.09 MHz Motorola 68000、標準Amiga 500、Kickstart 1.2。READMEには、vbccでビルドした68000コードをMusashiで検査し、実行ファイルをWinUAEのKickstart 1.2環境および実機で動かしたとある。READMEによるとTINY 2.1にはライセンスファイルがなく、利用条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 上流TINY 2.1から`TINY.C`、`TINY.BIN`、`README.TXT`を取得して`orig/`へ置く。README記載の順に実行する：`python build.py ref`、`python build.py convert`、`python build.py check`、`python build.py verify`、`python build.py amiga`、`python build.py gate`、`python build.py gui`。最後のコマンドはAmigaインターフェースを`build/tinygui`へビルドする。

## 変更履歴

- 2026-12-23: 初回登録
