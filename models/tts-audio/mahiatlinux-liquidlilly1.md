---
name: "LiquidLilly1"
genre: "tts-audio"
url: "https://huggingface.co/mahiatlinux/LiquidLilly1"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカードを直接取得できず、重み固有の利用条件と対応言語は不明。コードのMITライセンスを重みに適用できるかは未確認。"
model: "mahiatlinux/LiquidLilly1"
downloads: 0
likes: 11
created: "2026-12-19"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134894389088375086"]
fetched_at: "2026-12-21T11:48:14.384167+00:00"
---

# LiquidLilly1

## 出来ること

- ローカルで音声を聞きながら応答する全二重音声対話用モデル。作者によると発話中の割り込みに対応する。短い挨拶の聞き逃し、質問の反復、語尾の欠落が起こり得る。

## 目的・背景

- LFM3-Audio-2Bに対話用アダプターを組み合わせ、Caramel-2で生成途中の応答を音声化する。作者の説明ではブラウザーが80 msごとにマイク音声と再生音声を送信する。学習コードは未公開。

## 収録ファイル

- 公式READMEでは原精度版の重みを6.99 GB、別配布のINT8版を5.03 GBと記載。推論・量子化コードとブラウザーは[公式リポジトリ](https://github.com/mahiatlinux/LiquidLilly-stack)で提供。

## 実行条件

- Python 3.13とuv。macOSはApple silicon、macOS 15以降、ネイティブarm64 Pythonが必要。Intel MacとRosetta上のPythonは非対応と作者が明記。Linux x86-64ではBF16対応NVIDIA GPUとCUDA 13互換ドライバーが必要。MacはMLX/Metalを使用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリをcloneし、`uv sync --frozen --no-dev` を実行。原精度版は `.venv/bin/python -m liquidlilly.fetch` で取得し、`.venv/bin/python -m liquidlilly` で起動。ブラウザーで `127.0.0.1:8765` を開き、Start callを選んでマイクを許可する。INT8版は両コマンドに `--quantize int8` を付ける。

## 変更履歴

- 2026-12-22: 初回登録
