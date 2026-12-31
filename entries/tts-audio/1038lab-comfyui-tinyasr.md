---
name: "ComfyUI-TinyASR"
genre: "tts-audio"
url: "https://github.com/1038lab/ComfyUI-TinyASR"
repo: "1038lab/ComfyUI-TinyASR"
license: "GPL-3.0"
stars: 2
language: "Python"
created: "2026-12-30"
updated: "2026-12-31"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1496
archived: false
flags: ["unverified"]
risk_notes: "CPUのみで動作、処理速度、VRAM使用量などの性能値はREADME上の作者説明で、独立した実測ではない。実用時の再現性は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/aiaicreate/status/2138622476448043476"]
fetched_at: "2026-12-31T19:53:35.808863+00:00"
---

# ComfyUI-TinyASR

## 出来ること

- ComfyUIで音声をテキスト化するASRノードと、タイムスタンプ付き字幕を生成してSRT/TXT形式で保存できるノードを提供する。READMEによると、音声入力を16 kHzモノラルに変換し、言語を自動検出または指定できる。言語パックは初回利用時に取得され、取得後はオフラインで動作すると説明されている。

## 目的・背景

- READMEでは、多言語モデル一式を事前にまとめて配布する代わりに、言語ごとの小容量パックを必要時に取得する設計としている。CPUのみでの利用を想定すると作者は説明しているが、記載された速度・VRAM等の性能値は独立検証されていない。

## 依存関係

- ComfyUIが必要。READMEは音声入力としてComfyUIのAUDIO型を受け取ると説明し、初回利用時にHugging Face上の1038lab/TinyASRからモデルを取得すると記載している。

## 実行条件

- READMEの説明ではCPUのみで実行し、GPU VRAMを使わない。対応OS、必要なPython/ComfyUIのバージョン、CPU・RAM要件は提示されたREADME本文から確認できない。

対応言語: 音声認識入力としてREADMEに日本語、英語、中国語、韓国語など94言語バリアントを記載。（出典: https://github.com/1038lab/ComfyUI-TinyASR）
日本語対応: 日本語音声の認識に対応する言語パックja.tzfをREADMEに記載。（出典: https://github.com/1038lab/ComfyUI-TinyASR）

## 最短手順

- ComfyUIにノードパックを導入し、RecordAudioまたはLoadAudioなどのAUDIO出力をASR (TinyASR)へ接続する。字幕を保存する場合はSubtitle (TinyASR)に接続し、output_formatをsrtまたはtxtに設定する。languageはautoまたは対象言語を選び、初回実行時に必要なモデルパックを取得する。

## 変更履歴

- 2026-12-31: 初回登録
