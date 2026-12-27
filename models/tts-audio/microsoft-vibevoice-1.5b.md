---
name: "Microsoft VibeVoice-1.5B"
genre: "tts-audio"
url: "https://huggingface.co/microsoft/VibeVoice-1.5B"
model: "microsoft/VibeVoice-1.5B"
license: "mit"
downloads: 46737
likes: 2525
created: "2025-08-25"
updated: "2026-01-22"
flags: ["unverified"]
risk_notes: "Microsoft公式READMEは2025-09-05にVibeVoice-TTSのコードをリポジトリから削除したと記載し、現行のTTS文書も利用手順を無効化と案内。Hugging Faceモデルカードでは対象モデルがInference Providerに未デプロイと表示されており、「Hugging Faceでワンクリック利用」は確認できない。モデルカードは研究目的に限定し、商用・実運用を推奨しないとしている。投稿の「無料」は料金条件の一次資料で確認できず、料金体系は不明。長尺・4話者などはMicrosoftの説明であり、独立実測ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131325448672227636"]
fetched_at: "2026-12-27T18:36:55Z"
---

# Microsoft VibeVoice-1.5B

## 出来ること

- テキストから長尺の会話音声を合成するTTSモデル。Microsoftのモデルカードは最大約90分、最大4話者に対応すると説明している。英語・中国語以外は未対応言語として扱われ、非音声の音楽や効果音の生成用途ではない。

## 目的・背景

- Microsoft Researchによる研究開発向けモデル。長尺の複数話者会話音声生成を目的とし、モデルカードは商用・実運用について追加のテストと開発なしには推奨しないとしている。

## 収録ファイル

- Hugging Faceの対象モデルページにモデルファイルとモデルカードが掲載されている。Microsoft公式READMEはTTSコードをリポジトリから削除したと告知している。

## 実行条件

- モデルカードのTransformers例では `transformers` と `accelerate` を使い、モデルを読み込む。対象モデルはHugging Face Inference Providerに未デプロイと表示されている。現行の公式READMEおよびTTS文書では公式コードによる実行手順が無効化されており、投稿にあるワンクリック利用は確認できない。

対応言語: 英語・中国語。Microsoftのモデルカードは当該モデルが英語と中国語のデータのみで訓練されたと説明し、その他の言語を未対応としている。（出典: https://huggingface.co/microsoft/VibeVoice-1.5B）
日本語対応: 日本語は未対応。モデルカードの説明では英語・中国語以外の出力は未対応で、理解不能または不適切になる可能性がある。（出典: https://huggingface.co/microsoft/VibeVoice-1.5B）

## 使い方

- モデルカードにはTransformersの `pipeline("text-to-speech", model="microsoft/VibeVoice-1.5B")` および `AutoProcessor` / `AutoModelForTextToWaveform` を使う読み込み例がある。ただし現行の公式GitHub TTS文書は「Disabled due to widespread misuse」と案内し、READMEもTTSコード削除を告知しているため、記載例の現在の実行可能性は未確認。

## 変更履歴

- 2026-12-27: 初回登録
