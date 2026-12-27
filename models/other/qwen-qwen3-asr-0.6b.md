---
name: "Qwen3-ASR-0.6B"
genre: "other"
url: "https://huggingface.co/Qwen/Qwen3-ASR-0.6B"
model: "Qwen/Qwen3-ASR-0.6B"
license: "apache-2.0"
downloads: 237704
likes: 410
created: "2026-01-28"
updated: "2026-01-30"
flags: ["unverified"]
risk_notes: "投稿の「16GBメモリのMac / 8GB VRAMのPC」という推奨構成について、このモデルカードでは当該構成での動作保証を確認できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:31:50.665499+00:00"
---

# Qwen3-ASR-0.6B

## 出来ること

- 音声からの文字起こしと音声言語の識別に対応。公式モデルカードはQwen3-ASR-0.6Bについて、オフライン／ストリーミング推論と長時間音声の処理を説明している。日本語を含む30言語と22種類の中国語方言を対応対象として掲載。精度や速度に関する評価値は公式資料による報告であり、利用環境での独立検証ではない。

## 目的・背景

- Qwen3-ASRシリーズの0.6Bパラメータ版。公式資料では、モデル重みと推論フレームワークを公開し、音声認識・言語識別に利用できると説明している。

## 収録ファイル

- Hugging Faceのモデルリポジトリに、README.md、設定・トークナイザー関連ファイル、および1.88 GBのmodel.safetensorsが掲載されている。

## 実行条件

- 公式QuickstartはPython 3.12の隔離環境、qwen-asrパッケージ、TransformersまたはvLLMバックエンドを案内している。vLLMバックエンドは追加依存として qwen-asr[vllm] を指定。FlashAttention 2は任意の推奨事項として記載され、利用には対応ハードウェアとfloat16またはbfloat16でのロードが必要。投稿にあるMac／GPUメモリ構成での実行可否は公式資料から確認できない。

対応言語: 音声認識・言語識別: 中国語、英語、広東語、アラビア語、ドイツ語、フランス語、スペイン語、ポルトガル語、インドネシア語、イタリア語、韓国語、ロシア語、タイ語、ベトナム語、日本語、トルコ語、ヒンディー語、マレー語、オランダ語、スウェーデン語、デンマーク語、フィンランド語、ポーランド語、チェコ語、フィリピノ語、ペルシア語、ギリシャ語、ハンガリー語、マケドニア語、ルーマニア語。公式資料では別途22種類の中国語方言も対応対象としている。（出典: https://huggingface.co/Qwen/Qwen3-ASR-0.6B）
日本語対応: 音声認識の対応言語一覧に日本語 (ja) を含む。（出典: https://huggingface.co/Qwen/Qwen3-ASR-0.6B）

## 使い方

- 公式手順では `pip install -U qwen-asr` でTransformersバックエンドを導入し、`Qwen3ASRModel.from_pretrained("Qwen/Qwen3-ASR-0.6B", ...)` でモデルをロード、`model.transcribe(audio=..., language=None)` で自動言語識別付き文字起こしを行う。音声入力にはローカルパス、URL、base64、または `(np.ndarray, sr)` を利用できる。重みの手動取得には `huggingface-cli download Qwen/Qwen3-ASR-0.6B --local-dir ./Qwen3-ASR-0.6B` の例がある。

## 変更履歴

- 2026-12-27: 初回登録
