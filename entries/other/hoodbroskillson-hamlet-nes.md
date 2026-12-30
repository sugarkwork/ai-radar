---
name: "Hamlet on the NES"
genre: "other"
url: "https://github.com/hoodbroskillson/hamlet-nes"
repo: "hoodbroskillson/hamlet-nes"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 106
archived: false
flags: ["unverified"]
risk_notes: "参照実行はNTSCタイミングのRatNESで確認されており、物理NESでの再生は未確認。新規ビルドでは音声合成の差によりポーリング数が変わる場合がある。生成物にはメディアが含まれ、READMEは出力ディレクトリを非公開に保つよう記載している。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/nagi_aiwatch/status/2138278073187627110"]
fetched_at: "2026-12-30T17:50:36.455560+00:00"
---

# Hamlet on the NES

## 出来ること

- READMEによると、ローカルのROM、テキスト、音声モデル、プレイヤーのチェックアウトを使い、台詞の合成・タイミング調整・音声ミックス・舞台描画を行い、コントローラー入力ストリームなどの出力を作成できる。`--render`を付けるとRatNESによるキャプチャ、検証、映像のmuxも行う。

## 目的・背景

- 『Hamlet』全五幕を『Super Mario Bros.』内で上演する制作物。READMEは、既存のゲーム性能プレイヤーが任意コード実行（ACE）を使い、二つのコントローラーポートをメディアストリームとして使う構成だと説明している。

## 依存関係

- README記載の制作入力は、指定ハッシュのWorld版ROM、Project GutenbergのUTF-8テキスト、Piper en_GB-vctk-mediumと対応する`.onnx.json`、指定データファイルを備えた`do-the-mario-ace`チェックアウト。Python依存関係は`requirements.txt`。映像レンダリングには`rustc`、ネイティブリンカー、FFmpegが必要とされる。

## 実行条件

- READMEはPython 3.12の仮想環境を指定し、入力・出力をチェックアウト外に置く手順を示す。監査とテストは標準ライブラリのみでオフライン実行できると記載。参照実行はRatNESのNTSCタイミングで確認され、物理NES再生は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Python 3.12の仮想環境を有効化し、`python -m pip install -r requirements.txt`を実行後、ROM・テキスト・音声モデル・エンジンの各ローカルパスと新規出力先を指定して`python build.py --rom ../inputs/world.nes --text ../inputs/pg1524.txt --voice ../inputs/en_GB-vctk-medium.onnx --engine ../do-the-mario-ace --out ../hamlet-build`を実行する。映像化には同じコマンドへ`--render`を追加する。

## 変更履歴

- 2026-12-30: 初回登録
