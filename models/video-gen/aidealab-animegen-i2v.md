---
name: "AnimeGen I2V"
genre: "video-gen"
url: "https://huggingface.co/aidealab/AnimeGen-I2V"
model: "aidealab/AnimeGen-I2V"
license: "apache-2.0"
downloads: 112527
likes: 54
created: "2026-06-17"
updated: "2026-07-13"
flags: ["unverified"]
risk_notes: "モデルカード記載の画質・動きの特性や制限は配布者の説明で、独立した実機評価ではありません。READMEは英語プロンプトを推奨していますが、日本語プロンプトの対応範囲は明記されていません。利用時は基盤モデルと依存ライブラリの利用条件も確認してください。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/alfredplpl/status/2138552343704870962"]
fetched_at: "2026-12-31T12:06:14.024513+00:00"
---

# AnimeGen I2V

## 出来ること

- 配布元は、アニメ調の画像から動画を生成するモデルとして説明しています。アニメ調の動画生成、アニメーションのプリビジュアライゼーション、ストーリーボード案やキャラクターの動きの検討などを用途に挙げています。実写風の動画生成を意図したモデルではないとしています。

## 目的・背景

- AIdeaLabがWan 2.2 I2V A14Bを基盤に追加学習したDiffusion Transformerモデルです。配布元は、アニメ調の動き・キャラクター表現・色構成・視覚的一貫性の改善を目的として説明しています。これらの改善効果は配布元の記述です。

## 収録ファイル

- モデルリポジトリにはtransformer、transformer_2、README、LICENSE、サンプル画像および動画が掲載されています。ComfyUI向けとしてhigh_noiseとlow_noiseの重みも案内されています。

## 実行条件

- 配布元の例はPython、PyTorch、Diffusersを使用し、Transformers、Accelerate、PEFTなどを依存ライブラリに挙げています。高性能なNVIDIA GPUを推奨し、ローカル推論ではRTX 4090以上を推奨しています。例ではbfloat16、CPU offload、Wan 2.2 VAEとWan2.2-Lightning LoRAを利用します。

対応言語: READMEは英語プロンプトを推奨。ほかの入力言語の対応範囲は明記されていない。（出典: https://huggingface.co/aidealab/AnimeGen-I2V/blob/main/README.md）
日本語対応: 日本語プロンプトへの対応可否・範囲は不明。日本のアニメ調を対象とする説明はあるが、日本語入力への対応を示す根拠にはならない。（出典: https://huggingface.co/aidealab/AnimeGen-I2V/blob/main/README.md）

## 使い方

- 公式READMEのDiffusers例では、画像を読み込み、WanImageToVideoPipelineに画像とプロンプトを渡し、生成フレームを動画に書き出します。READMEにはComfyUI用のhigh_noise/low_noise重みの案内もあります。

## 変更履歴

- 2026-12-31: 初回登録
