---
name: "Kitten TTS 2 Mini"
genre: "tts-audio"
url: "https://huggingface.co/KittenML/kitten-tts-2-mini"
model: "KittenML/kitten-tts-2-mini"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカード上部の使用例には旧パッケージ名 kittentts があるが、同カードのUsageと公式READMEは kittenml を使用している。現行の手順には kittenml を採用した。日本語の音質・読み精度について独立評価は確認していない。"
downloads: 35388
likes: 76
created: "2026-11-13"
updated: "2026-11-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123551142647095795"]
fetched_at: "2026-12-25T07:08:06Z"
---

# Kitten TTS 2 Mini

## 出来ること

- 入力テキストから24 kHzの音声を生成するTTSモデル。82Mパラメータ、16言語、118音声を収録すると公式モデルカードは説明している。日本語にはYuki、Sakura、Haruka、Aoi、Harutoの音声が掲載されている。ONNXのint8・int4とPyTorchのfloat32を選択できる。

## 目的・背景

- ローカルでの多言語読み上げ向けに、CPUで動作する小型の音声合成モデルとして配布されている。公式技術文書によると、日本語の音素変換にはmisakiの日本語G2Pを使用する。音声クローニングや感情制御は別モデルの説明と区別し、本モデルの機能としては扱わない。

## 収録ファイル

- config.json、vocab.json、kitten_tts_2_mini.onnx（82.7 MB）、kitten_tts_2_mini_int4.onnx（47.5 MB）、kitten_tts_2_mini.safetensors（327 MB）、言語別のvoices_*.npz、g2pディレクトリを配布。モデル・音声パック・同梱G2PファイルはApache-2.0と記載されている。

## 実行条件

- 公式READMEはPython 3.10以降を案内。Miniの既定バックエンドはONNX RuntimeでCPU実行が可能。int4にはonnxruntime 1.20以降が必要。日本語G2Pには kittenml[ja] の追加依存を導入する。PyTorchを使う場合はbackend="torch"を指定し、CUDA利用時は対応するPyTorch環境が必要。

対応言語: Miniの音声合成対象は英語、ドイツ語、スペイン語、イタリア語、ブラジルポルトガル語、ロシア語、ヒンディー語、フランス語、デンマーク語、フィンランド語、日本語、韓国語、オランダ語、スウェーデン語、スワヒリ語、トルコ語。（出典: https://raw.githubusercontent.com/KittenML/KittenTTS/main/docs/kitten-tts-2-tiny.md）
日本語対応: Miniは日本語テキストからの音声合成に対応。モデルカードにjaの音声一覧があり、公式技術文書はmisakiの日本語G2Pと追加インストールを指定する。（出典: https://huggingface.co/KittenML/kitten-tts-2-mini）

## 使い方

- まず `pip install "kittenml[ja]" soundfile` を実行する。次に `from kittenml import KittenTTS` と `import soundfile as sf` を読み込み、`m = KittenTTS("KittenML/kitten-tts-2-mini")` で初期化する。`audio = m.generate("こんにちは。音声合成のテストです。", voice="Sakura", language="ja")` で生成し、`sf.write("out.wav", audio, m.sample_rate)` で保存する。音声一覧は `m.available_voices` で確認できる。小さいONNX重みを使う場合は初期化時に `weights="int4"` を指定する。

## 変更履歴

- 2026-12-25: 初回登録
