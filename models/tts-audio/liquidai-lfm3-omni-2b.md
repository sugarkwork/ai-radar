---
name: "LFM3-Omni-2B"
genre: "tts-audio"
url: "https://huggingface.co/LiquidAI/LFM3-Omni-2B"
model: "LiquidAI/LFM3-Omni-2B"
license: "other"
flags: ["unverified"]
risk_notes: "投稿文の「音声エンコーダ元モデル」という説明は公式モデルカードの位置づけと一致しない。公式資料に記載された機能・言語・実行手順は独立した実機検証を行っていない。"
downloads: 26403
likes: 604
created: "2026-10-21"
updated: "2026-12-18"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131318030990991568"]
fetched_at: "2026-12-27T19:23:17Z"
---

# LFM3-Omni-2B

## 出来ること

- 公式モデルカードでは、テキスト・画像・動画・16 kHz音声を入力し、テキスト、24 kHz音声、またはテキストと音声の交互出力を行うモデルと説明されている。音声認識、音声合成、画像についての音声質問、動画と音声を合わせた質問応答の使用例がある。

## 目的・背景

- Liquid AIのLFM3ファミリーに属する、総パラメータ数2.17Bのポストトレーニング済み統合マルチモーダルモデル。投稿では音声エンコーダ元モデルとして紹介されているが、公式資料ではLFM3バックボーン、視覚エンコーダ、因果音声エンコーダ、LiquidCodec音声トークナイザーを含むモデルとして説明されている。

## 収録ファイル

- Hugging Faceリポジトリにモデルチェックポイントと利用コードが掲載されている。公式カードはBF16、GGUF、OpenVINOのチェックポイント形式を案内し、このリポジトリのクイックスタートではモデル・プロセッサのカスタムコードとaudio_tokenizer/内の重みを利用する。

## 実行条件

- 公式Transformers例は transformers>=5.20.2、torch、torchvision、torchcodec、accelerate、pillow、librosa、soundfileをインストールし、trust_remote_code=Trueでモデルとプロセッサを読み込む。例ではCUDA利用時にbfloat16、CPU時にfloat32を選択する。公式カードはBF16をGPU向け、GGUFをCPU・GPU向け、OpenVINOのINT4/INT8/FP16をIntelハードウェア向けとして案内。必要メモリや最低GPU要件は確認できていない。

対応言語: 公式カード記載のテキスト言語: 英語、アラビア語、中国語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、スペイン語、ベトナム語、タイ語、インドネシア語、ヒンディー語、ロシア語、ポーランド語。音声言語・ロケール: アラビア語、デンマーク語、ドイツ語、ギリシャ語、英国英語、米国英語、フィンランド語、フランス語、ヘブライ語、イタリア語、日本語、韓国語、オランダ語、ポーランド語、ポルトガル語、スペイン語、スウェーデン語、トルコ語、中国語。（出典: https://huggingface.co/LiquidAI/LFM3-Omni-2B）
日本語対応: 公式カードは日本語をテキスト対応言語と音声言語・ロケールの両方に記載している。音声合成の例は対応言語リストから指定する方式。（出典: https://huggingface.co/LiquidAI/LFM3-Omni-2B）

## 使い方

- 公式カードのTransformers例ではAutoModelForMultimodalLM.from_pretrainedとAutoProcessor.from_pretrainedで読み込み、processor.apply_chat_templateで入力を整形してmodel.generateを呼び出す。音声出力はgeneration_mode="audio"、テキストと音声の交互出力はgeneration_mode="interleaved"を指定し、音声生成例ではaudio_temperature=0.4、audio_repetition_penalty=1.2を使う。

## 変更履歴

- 2026-12-27: 初回登録
