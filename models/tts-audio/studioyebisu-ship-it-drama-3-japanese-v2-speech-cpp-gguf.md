---
name: "Drama-3-Japanese GGUF for speech.cpp"
genre: "tts-audio"
url: "https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-v2-speech-cpp-gguf"
license: "other"
downloads: 0
likes: 1
created: "2026-12-27"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "配布ページのモデルツリーと本文は量子化元をAratako/Drama-3-Japaneseと記載しており、投稿文・URLのv2表記とは一致しない。v2由来かはこの配布ページから確認できない。ページ記載の速度・VRAM・出力確認は配布者による報告で、独立検証ではない。"
model: "StudioYebisu-ship-it/Drama-3-Japanese-v2-speech-cpp-gguf"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/studio_yebisu/status/2137201751845675253"]
fetched_at: "2026-12-27T15:55:31Z"
---

# Drama-3-Japanese GGUF for speech.cpp

## 出来ること

- 配布者は、GGUF量子化モデルをspeech.cppまたはaudio.cppで使う日本語TTS・ゼロショット音声クローン向けとして紹介している。Q4_K、Q5_K、small-IQ3_XXS、audio.cpp用IQ3_XXSの4種類を掲載。

## 目的・背景

- 配布者の説明では、日本語データで層化したimatrix校正を行ったGGUF量子化版。配布ページの本文・モデルツリーで示す量子化元はAratako/Drama-3-Japanese。投稿文にあるv2との対応はページ上で確認できない。

## 収録ファイル

- 配布ページにはGGUF 4種、GGUF sidecar JSON、2種のspeech.cppパッチ、silence_codes.json、タグ一覧、ライセンス・NOTICE、SHA-256一覧、WAVサンプルが記載されている。

## 実行条件

- 配布ページの目安では、Q4_Kは約23.21 GiB、Q5_Kは約26.96 GiBのVRAMを想定し、VulkanまたはCPUを推奨。small-IQ3_XXSは約11.48 GiBでCUDA/Vulkan向け、audio.cpp用は約11–12 GiB。ページ記載のパッチ手順はspeech.cpp v0.11.2対象。

対応言語: 日本語TTS向けとして配布者が説明。元モデル作者のモデルカードは日本語テキストからの音声生成を明記し、他言語の性能は評価していないとしている。（出典: https://huggingface.co/Aratako/Drama-3-Japanese）
日本語対応: 日本語入力のTTSに対応すると元モデル作者が明記。配布GGUFの量子化元としてページが記すのはDrama-3-Japaneseであり、投稿文のv2モデルとの一致は未確認。（出典: https://huggingface.co/Aratako/Drama-3-Japanese）

## 使い方

- 配布ページはspeech.cppでの例として、参照音声と正確な書き起こしからvoiceファイルを作り、`speech tts`にモデル・device・voice・テキストを渡してWAVを生成する手順を掲載。CUDA用small版ではパッチ適用後にCUDA有効でビルドする例もある。

## 変更履歴

- 2026-12-27: 初回登録
