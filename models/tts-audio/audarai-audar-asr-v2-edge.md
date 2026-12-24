---
name: "Audar-ASR-V2-Edge"
genre: "tts-audio"
url: "https://huggingface.co/audarai/Audar-ASR-V2-Edge"
model: "audarai/Audar-ASR-V2-Edge"
license: "other"
flags: ["unverified"]
risk_notes: "AudarAIは商用利用についてCommunity Licenseの閾値を超える場合は別途ライセンスが必要と説明しているが、閾値や具体的な条件は今回確認できていない。商用導入前にライセンス本文を確認すること。"
downloads: 0
likes: 10
created: "2026-12-17"
updated: "2026-12-22"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136107127340925226"]
fetched_at: "2026-12-24T18:50:39Z"
---

# Audar-ASR-V2-Edge

## 出来ること

- アラビア語音声認識をローカル環境で実行するモデル。AudarAIの公式記事は、Python MLX、ネイティブC++、PyTorchのランタイムとローカルWeb UIを案内している。記事の説明では、アラビア語の地域方言、英語、アラビア語と英語が混在する音声を対象としている。

## 目的・背景

- AudarAIは、音声をクラウドへ送れない環境でも使えるアラビア語音声認識を目的として本モデルを紹介している。公式記事に掲載されたWER・CER・速度は同社の内部評価であり、独立した実測結果ではない。記事は、北アフリカ方言、話者の重なり、非常にノイズの多い録音、密度の高いアラビア語・英語混在音声を課題として挙げ、モバイルや組み込み機器での性能は未確立としている。

## 収録ファイル

- 今回、Hugging Faceのモデルカード本文とファイル一覧を直接取得できなかったため、収録ファイルの構成は確認できていない。

## 実行条件

- AudarAI公式記事によると、Apple SiliconではMLX/Metal上のネイティブC++実行例を示し、NVIDIA GPU向けにはPyTorch実行例を示している。記事記載の速度やメモリ値は作者による評価で、環境や設定に依存する。記事ではC++ランタイムは速度を優先し、認識精度が多少変わり得るとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- AudarAI公式記事は、Hugging Face配布ページでPython MLX、ネイティブC++、PyTorchのランタイム、ローカルWeb UI、クイックスタート例を提供すると案内している。今回、配布ページ上のREADME本文を取得できず、個別の導入コマンドや依存関係は確認できていない。

## 変更履歴

- 2026-12-24: 初回登録
