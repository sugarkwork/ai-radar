---
name: "Overtone"
genre: "tts-audio"
url: "https://huggingface.co/mrfakename/overtone"
model: "mrfakename/overtone"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "作者READMEは実験的リリースで、出力に可聴アーティファクトが残る可能性があると説明している。復元効果は作者の説明であり、独立した実測としては確認していない。"
downloads: 0
likes: 180
created: "2026-12-12"
updated: "2026-12-18"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2132080012895703516"]
fetched_at: "2026-12-27T02:20:57.134360+00:00"
---

# Overtone

## 出来ること

- 作者READMEによると、低ビットレートのMP3、AAC、Ogg Vorbis、Opusやローパスフィルター済みのステレオ音声を、2回のflow-matching stepで48 kHz帯域へ復元する音声-to-音声モデル。

## 目的・背景

- 圧縮や帯域制限で失われた音声帯域の復元を目的とする。作者は実験的リリースであり、出力に可聴アーティファクトが残る可能性を説明している。

## 収録ファイル

- 対象Hugging Faceモデルページのファイル構成は、この確認では取得できず詳細不明。作者READMEはbase（30.8M parameters、FP16 61.6 MB）とsmall（18.7M parameters、FP16 37.4 MB）の重みがHugging Faceにあると案内している。

## 実行条件

- 作者READMEにはPythonパッケージとしての導入方法とCLI・Python APIの例がある。対応OS、必要な依存関係の全容、最低限のハードウェア要件は確認したREADME記載範囲では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README記載のCLI例は `overtone input.mp3 output.flac`。smallとFP16/BF16 autocastを指定する例は `overtone input.mp3 output.flac --model small --fp16`。Python APIでは `Overtone.from_pretrained("mrfakename/overtone", variant="base", fp16=True)` で読み込み、`enhance_file("input.mp3", "output.flac", steps=2)` を呼び出す。

## 変更履歴

- 2026-12-27: 初回登録
