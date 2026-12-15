---
name: "Sophon-Realtime v1"
genre: "tts-audio"
url: "https://huggingface.co/adventists-ai/Sophon-Realtime-v1"
model: "adventists-ai/Sophon-Realtime-v1"
license: "apache-2.0"
downloads: 227
likes: 142
created: "2026-11-07"
updated: "2026-12-03"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2120360114133913744"]
fetched_at: "2026-12-15T08:09:50Z"
---

# Sophon-Realtime v1

## 出来ること

- モデルカードの説明では、音声を聞きながら発話する全二重音声モデルのファミリー。会話中の間や割り込みに応じてターンを判断し、音声の調子を聞き取り、笑い・ため息・咳・呼吸などのタグを発話音声で表現するとしている。これは作者の機能説明であり、独立した実機検証ではない。

## 目的・背景

- 作者は、自然な会話のターン交替、話し方の調子の理解、表情のある音声出力を目指すモデルとして紹介している。v1はTag、Flash、E2Eの各ビルドがあり、モデルカード上では音声化方式や速度・表現性が異なる。

## 収録ファイル

- 対象のHugging Faceリポジトリは32B-Tagの重みを収録し、thinker/、talker/、voices/、config.jsonを含むとモデルカードに記載。作者によればSophon-Realtime-32B-Tagと同一の重み。

## 実行条件

- モデルカードのTagクイックスタートはPython 3.12、Linux、CUDA 13を条件として案内し、初回起動時に約42 GBの重みをダウンロードすると記載。1基の80 GB GPUを前提とする説明もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のTagクイックスタート例：

```bash
pip install "sophon-realtime[trt]"
sophon-realtime serve
```

初回起動時に重みを取得し、ポート8000でサーバーを起動する手順。別手段として `hf download adventists-ai/Sophon-Realtime-v1 --local-dir Sophon-Realtime-32B-Tag` で重みを取得する例も掲載されている。動作は独立検証していない。

## 変更履歴

- 2026-12-15: 初回登録
