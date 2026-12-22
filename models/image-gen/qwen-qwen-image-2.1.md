---
name: "Qwen-Image-2.1"
genre: "image-gen"
url: "https://huggingface.co/Qwen/Qwen-Image-2.1"
model: "Qwen/Qwen-Image-2.1"
license: "other"
downloads: 356152
likes: 3867
created: "2026-09-14"
updated: "2026-09-30"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2135006802190516451"]
fetched_at: "2026-12-21T20:43:41Z"
---

# Qwen-Image-2.1

## 出来ること

- 公式モデルカードでは、テキストからの画像生成、画像編集、透明背景を含むRGBA画像生成に対応すると説明されている。また、最大10枚の参照画像を使う編集や、円・注釈・マスクによる局所編集も記載されている。これらは提供元の説明であり、独立評価としては扱わない。

## 目的・背景

- Qwenファミリーの画像生成・編集モデルとして公開されている。モデルカードは、視覚生成部分が7Bパラメータであると説明している。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリにある配布ファイルを参照。モデルカード上のテンソル形式はBF16。

## 実行条件

- 公式手順はPyTorch 2.4.0以上、Transformers 5.17以上、Git版Diffusers、Accelerate、Pillowの導入を例示し、CUDAでの実行例を掲載。メモリ使用量を抑える例としてCPU offloadも記載されている。必要な実機メモリや各環境での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、DiffusersのQwenImage21Pipelineを読み込み、プロンプトと画像サイズ、推論ステップ数、乱数seedを指定して生成し、結果を保存する。画像編集では入力画像と編集指示を渡す。実行例は公式資料に基づく手順で、こちらでは実行していない。

## 変更履歴

- 2026-12-22: 初回登録
