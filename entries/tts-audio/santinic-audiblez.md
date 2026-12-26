---
name: "Audiblez"
genre: "tts-audio"
url: "https://github.com/santinic/audiblez"
repo: "santinic/audiblez"
license: "MIT"
stars: 9176
language: "Python"
created: "2025-01-14"
updated: "2026-02-27"
forks: 811
open_issues: 69
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12274
archived: false
flags: ["unverified"]
risk_notes: "変換時間の数値はREADMEに記載された作者の報告であり、独立した実測ではありません。READMEではApple Silicon非対応とされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132523799723782216"]
fetched_at: "2026-12-26T14:48:26.300356+00:00"
---

# Audiblez

## 出来ること

- EPUB電子書籍を読み込み、Kokoroの音声合成を使って章ごとのWAVファイルと、全体をまとめたM4B形式のオーディオブックを生成します。GUI、音声の選択、速度変更（0.5〜2.0）、章の選択、CUDA指定に対応するとREADMEに記載されています。

## 目的・背景

- 電子書籍からオーディオブックを作成するツールです。READMEはKokoro-82Mを音声合成に使用すると説明しています。

## 依存関係

- CLI利用にはPython 3、espeak-ng、ffmpegが必要です。GUIには追加でpillow、wxpythonが必要で、Ubuntu/Debianではlibgtk-3-devも必要とREADMEにあります。CUDA利用には対応するPyTorchのインストールが必要です。

## 実行条件

- README記載の対応環境はLinux、Windows、Macです。MacではApple Siliconを現時点でサポートしないと記載されています。M4B出力にはffmpegが必要です。

対応言語: Kokoro音声モデルはREADME記載で米国英語、英国英語、スペイン語、フランス語、ヒンディー語、イタリア語、日本語、ブラジルポルトガル語、中国語に対応。（出典: https://github.com/santinic/audiblez）
日本語対応: 日本語音声に対応するとREADMEに記載。音声一覧には日本語音声コード jf_alpha、jf_gongitsune、jf_nezumi、jf_tebukuro、jm_kumo がある。（出典: https://github.com/santinic/audiblez）

## 最短手順

- Ubuntu/Debianでは `sudo apt install ffmpeg espeak-ng`、Macでは `brew install ffmpeg espeak-ng` の後に `pip install audiblez` を実行します。続けて `audiblez book.epub -v af_sky` で変換できます。GUIは `pip install audiblez pillow wxpython` の後に `audiblez-ui` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
