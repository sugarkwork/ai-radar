---
name: "MovieRoll"
genre: "video-gen"
url: "https://huggingface.co/yunyangge/MovieRoll"
model: "yunyangge/MovieRoll"
license: "other"
flags: ["unverified"]
risk_notes: "投稿記載のRTX 5060でのRAM使用量・生成時間・Windows上の回避策は独立確認できていない。公式モデルカードはネイティブ実行にGPUメモリ96 GBが必要でCPU offload未対応と記載しており、投稿の8 GB環境に関する条件とは前提が異なる。Tencent Hunyuan Community LicenseはEU・英国・韓国を対象地域から除外し、利用条件への同意と認証が必要。"
downloads: 0
likes: 48
created: "2026-11-12"
updated: "2026-12-18"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hiwise_aigc/status/2138447552169304458"]
fetched_at: "2026-12-31T05:12:11.903538+00:00"
---

# MovieRoll

## 出来ること

- テキストからの動画生成（T2V）と画像からの動画生成（I2V）に対応するMovieRollのBaseおよびDistilledモデル重みを配布。公式モデルカードの例では、distilled/t2vを使い単一GPUで30秒の動画を生成する手順が掲載されている。

## 目的・背景

- 長尺動画のストリーミング生成を目的とする、BaseからDistilledへつなぐフレームワーク。公式プロジェクトページは、rolling windowによる生成、履歴コンテキスト管理、長いrolloutの蒸留手法を説明している。効果の評価は公式資料の説明であり、ここでは独立に検証していない。

## 収録ファイル

- モデルカードによると、Base、distilled/t2v、distilled/i2vのチェックポイントがあり、各チェックポイントフォルダにはconfig.jsonとmodel.safetensorsを収録。共有VAEとテキストエンコーダーの重みは別途必要。

## 実行条件

- 公式モデルカードのネイティブ実行例ではGPUメモリ96 GBの環境で全パイプラインを収容できるとされ、CPU offloadは未対応。重みの取得にはリポジトリ条件への同意とHugging Face認証が必要。投稿者はRTX 5060での8 GB VRAM設定、RAM使用量、速度、Windowsでの変更点を報告しているが、これらは投稿者の環境での記述で、独立確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順: Hugging Face CLIで認証し、MovieRollからbase、distilled/t2v、distilled/i2vのいずれかを取得する。さらにtencent/HunyuanVideo-1.5のVAE、Qwen/Qwen2.5-VL-7B-Instruct、google/byt5-small、AI-ModelScope/Glyph-SDXL-v2の共有重みを取得し、公式コードリポジトリの環境設定に従って実行する。具体的な生成コマンドとI2V・複数イベント・複数GPU向け手順はモデルカードおよび公式GitHub READMEを参照。配布重みはゲート付き。

## 変更履歴

- 2026-12-31: 初回登録
