---
name: "G-STAR"
genre: "image-gen"
url: "https://huggingface.co/DAGroup-PKU/G-star"
model: "DAGroup-PKU/G-star"
license: "mit"
downloads: 202
likes: 7
created: "2026-10-30"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "Hugging FaceのMIT表記と同配布物のLICENSEは確認できるが、モデル重み自体へのライセンス適用範囲は資料から切り分けられない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121514232185290910"]
fetched_at: "2026-12-15T06:58:24Z"
---

# G-STAR

## 出来ること

- 公式READMEは、テキストからの画像生成、指示による画像編集、画像理解、事前学習とSFTを説明している。Hugging Face配布には生成モデル、編集モデル、tokenizer、対応リファイナーなどがある。

## 目的・背景

- 公式READMEの説明では、空間圧縮に応じてグループサイズを拡大し、画像トークン列を短くしながら名目上の情報量を保つ離散自己回帰画像生成の枠組み。半自己回帰ヘッドでグループ内のコード依存を扱う。品質・速度の数値は作者側の評価・測定として掲載されている。

## 収録ファイル

- Hugging Face配布にはモデル重みの分割ファイル、編集モデル、tokenizer、refinerとoneStep-SR2x_refiner、設定、Python実装、README、MANIFEST.json、VALIDATION.json、LICENSEが含まれる。完全なモデルと対応するtokenizer・refinerが推論に必要。

## 実行条件

- 公式インストール手順はPython 3.12とCUDA対応NVIDIA GPUを前提としている。検証環境としてH100・80GB、PyTorch 2.6.0/CUDA 12.4などを記載し、PyTorch・FlashAttentionはGPUとCUDAランタイムに合わせるよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのInstallation & Usageに、仮想環境と依存関係の準備、Hugging Faceからモデルと対応するtokenizer/refinerを取得する手順、`inference.py`によるテキスト画像生成の実行例がある。公式記載の手順であり、この候補について実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
