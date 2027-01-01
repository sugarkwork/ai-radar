---
name: "Qwen3-ASR-1.7B"
genre: "tts-audio"
url: "https://huggingface.co/Qwen/Qwen3-ASR-1.7B"
model: "Qwen/Qwen3-ASR-1.7B"
license: "apache-2.0"
downloads: 1553071
likes: 1313
created: "2026-01-28"
updated: "2026-01-30"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2137792152315068599"]
fetched_at: "2027-01-01T14:43:28Z"
---

# Qwen3-ASR-1.7B

## 出来ること

- 音声からの文字起こしと音声言語の識別。公式資料では、音声・歌声・BGM付き楽曲を対象とし、オフライン推論とストリーミング推論に対応すると説明されている。単語等のタイムスタンプ出力は、別モデルのQwen3-ForcedAligner-0.6Bを併用する手順が示されている。

## 目的・背景

- Qwenチームが公開した音声認識モデル系列の1.7Bモデル。モデルカードにはQwen3-ASR系列の概要、対応言語、推論方法が掲載されている。

## 収録ファイル

- Hugging FaceのモデルページにはREADME.md、config.json、tokenizer_config.json、重みのsafetensorsファイル等が掲載されている。重みファイルは合計約4.7 GBと表示されている。

## 実行条件

- 公式手順はPython 3.12の分離環境を例示し、qwen-asrのインストール方法とTransformers／vLLMバックエンドを案内している。例ではCUDAデバイスを指定している。FlashAttention 2は任意の推奨事項で、対応ハードウェアが必要とされる。必要なVRAMやCPUのみでの実行条件は、参照したモデルカードで確定できない。

対応言語: 音声認識と言語識別: 中国語、英語、広東語、アラビア語、ドイツ語、フランス語、スペイン語、ポルトガル語、インドネシア語、イタリア語、韓国語、ロシア語、タイ語、ベトナム語、日本語、トルコ語、ヒンディー語、マレー語、オランダ語、スウェーデン語、デンマーク語、フィンランド語、ポーランド語、チェコ語、フィリピン語、ペルシャ語、ギリシャ語、ハンガリー語、マケドニア語、ルーマニア語、および中国語の22方言。（出典: https://huggingface.co/Qwen/Qwen3-ASR-1.7B）
日本語対応: 日本語音声の認識に対応すると公式モデルカードに明記されている。（出典: https://huggingface.co/Qwen/Qwen3-ASR-1.7B）

## 使い方

- 公式例ではqwen-asrを導入し、Qwen3ASRModel.from_pretrained("Qwen/Qwen3-ASR-1.7B", ...)でモデルを読み込み、transcribeに音声のローカルパス、URL、base64データまたは(np.ndarray, sr)を渡す。language=Noneで自動言語識別、言語名指定で固定できる。

## 変更履歴

- 2027-01-01: 初回登録
