---
name: "Integral-9B"
genre: "image-gen"
url: "https://huggingface.co/the-jb/Integral-9B"
model: "the-jb/Integral-9B"
license: "apache-2.0"
downloads: 210
likes: 15
created: "2026-11-24"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "モデルカードの例はCUDA、bfloat16、flash_attention_2を使うが、必要なGPU性能やVRAM量、依存パッケージの詳細なバージョンは明記されていない。評価値はモデル作者が記載したもので、独立実測ではない。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2126618612710494708"]
fetched_at: "2027-01-02T14:54:50Z"
---

# Integral-9B

## 出来ること

- モデルカードは、画像理解、テキストからの画像生成、画像編集を単一のマルチモーダルモデルで行えると説明している。生成では高さ・幅を32の倍数にする例があり、編集では入力画像を指定して指示文に沿った変更を生成する例が掲載されている。

## 目的・背景

- 作者は、事前学習済み視覚言語モデルの視覚表現を共有して理解と生成を扱う目的を掲げる。モデルカードではQwen3.5-9Bを基盤とし、Abstraction FusionとBlock-wise MoTを導入したと説明している。

## 収録ファイル

- Hugging FaceのモデルリポジトリにモデルカードとSafetensors形式のモデルが掲載されている。モデルカードの表示は11B params、F32およびBF16。

## 実行条件

- モデルカードの例では、公式GitHubリポジトリをcloneし、requirements.txtから依存関係を導入する。ロード例はCUDA、bfloat16、flash_attention_2を指定している。また、モデルの一部がfp32のまま残るため、ロード後にmodel.to(torch.bfloat16)を呼ばないよう注意書きがある。必要GPU性能、VRAM量、依存関係のバージョンはモデルカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには公式Python APIを使う手順がある。テキスト画像生成はIntegralProcessor.prepare_image_generationで入力を準備し、model.generate_imageで生成する。画像編集も同じ生成メソッドに入力画像と指示文を渡す。画像理解は画像と質問を含むメッセージをチャットテンプレートに通し、model.generateで回答を生成する。各コード例と設定はモデルカードを参照。

## 変更履歴

- 2027-01-02: 初回登録
