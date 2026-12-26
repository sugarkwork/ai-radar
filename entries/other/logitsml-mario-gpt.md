---
name: "Mario-GPT"
genre: "other"
url: "https://github.com/logitsml/mario-gpt"
repo: "logitsml/mario-gpt"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 957
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2136685574836928671"]
fetched_at: "2026-12-26T17:06:42.680535+00:00"
---

# Mario-GPT

## 出来ること

- READMEによると、6,232パラメータの小型言語モデルと6502推論エンジンをNESのRAM・VRAMに載せ、Mesen 2上でゲームパッドから質問を入力して回答を生成できます。READMEには作者による実行例として、複数の質問と出力、生成時間が掲載されています。

## 目的・背景

- READMEは、無改造の1985年版Super Mario Bros.を起動時から動かし、初回の入力ロード後はコントローラー入力なしで推論する研究・教育用デモと説明しています。Nintendoとは無関係で、ROMやゲーム素材はリポジトリに含めないと記載されています。

## 依存関係

- 実行・対話にはMesen 2と、利用者自身が用意する指定版のSuper Mario Bros. ROMが必要です。参照実装、テープ再生成、動画レンダリングにはPython 3.10以上、numpy、Pillowが必要とREADMEにあります。6502ソースの再組立にはcc65、動画のキャプチャ・レンダリングにはffmpegが必要です。

## 実行条件

- READMEはNTSCのWorld / Japan-USA PRG0 ROMを `roms/smb1.nes` に置くよう指定し、ROM検証コマンドと期待されるPRG+CHR本体のMD5を示しています。Mesen 2ではI/O・OSアクセス、invalid input、RAM起動状態などの設定が必要とされています。ROMの入手・権利条件は利用者側で確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の条件に合う自分のROMを `roms/smb1.nes` に置き、`python3 scripts/verify_rom.py roms/smb1.nes` で確認します。
2. Mesen 2でREADME指定の設定を行い、ROMを開きます。
3. Script Windowから `lua/play_demo.lua` を開いて実行し、Power Cycleします。自分の質問を入力する場合はスクリプト先頭の `INTERACTIVE = true` を設定します。

ソースから再構築する場合はREADMEに `pip install -r requirements.txt`、`make asm`、`make ref`、`make build` の手順があります。

## 変更履歴

- 2026-12-26: 初回登録
