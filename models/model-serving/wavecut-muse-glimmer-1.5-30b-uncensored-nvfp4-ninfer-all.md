---
name: "Muse Glimmer 1.5 30B Uncensored NVFP4 for NInfer-all"
genre: "model-serving"
url: "https://huggingface.co/WaveCut/Muse-Glimmer-1.5-30B-Uncensored-NVFP4-NInfer-all"
model: "WaveCut/Muse-Glimmer-1.5-30B-Uncensored-NVFP4-NInfer-all"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "作者は拒否応答の除去について短い動作確認のみを報告しており、除去の程度や他エンジンとの同等性は未確定。131,072トークンを超える文脈長はNInfer側で未検証。"
downloads: 91862
likes: 7
created: "2026-12-19"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135340585355513981"]
fetched_at: "2026-12-22T12:52:27Z"
---

# Muse Glimmer 1.5 30B Uncensored NVFP4 for NInfer-all

## 出来ること

- 配布元によると、テキスト生成、画像・動画入力、ツール呼び出し、DFlash2による推測デコードに対応。画像・動画には --vision を使用する。

## 目的・背景

- MetaのNVFP4モデルとOpenUncensoredの方向性アブレーションをNInfer v4形式にまとめた変換モデル。配布元は各層の出力にアブレーションを適用すると説明している。

## 収録ファイル

- Muse-Glimmer-1.5-30B-Uncensored-NVFP4-ninferall-v4.ninfer。モデルカードによると、テキスト重み、vision tower、DFlash2 drafter、アブレーション、tokenizer、chat templateを収録。容量17.98 GiB。

## 実行条件

- NInfer-all 2026-12-19.6以降が必要。Linux、Windowsまたは公式Dockerイメージを使用。対象ファイルは単一GPU向けで、パイプライン並列とテンソル並列には非対応。作者はRTX 3090 24 GBでの実行例を掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順に従い、hf download で対象ファイルを models ディレクトリに取得する。NInfer-allで ninfer models/Muse-Glimmer-1.5-30B-Uncensored-NVFP4-ninferall-v4.ninfer --max-context 8192 --reasoning-effort low --max-new 200 --prompt 'What is the capital of France? Reply with only the city name.' を実行する。

## 変更履歴

- 2026-12-22: 初回登録
