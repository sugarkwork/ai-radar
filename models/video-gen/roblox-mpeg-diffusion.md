---
name: "Roblox MPEG Diffusion"
genre: "video-gen"
url: "https://huggingface.co/Roblox/mpeg-diffusion"
model: "Roblox/mpeg-diffusion"
license: "apache-2.0"
downloads: 0
likes: 32
created: "2026-11-09"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "配布重みはApache-2.0。READMEは第三者コードと実行時モデルに各自のライセンスが適用されるとしているため、利用前にNOTICEと各モデルの条件も確認すること。生成品質の独立検証は未実施。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132023497220145466"]
fetched_at: "2026-12-27T03:10:57.998527+00:00"
---

# Roblox MPEG Diffusion

## 出来ること

- 高解像度の被写体領域と低解像度の背景領域を組み合わせて動画を生成する、Wan2.1ベースのmixed-resolution方式。モデルカードには14B版（704×1280）と1.3B版（480×832）の重みが掲載されている。これは配布元の説明であり、生成品質を独立に実測した結果ではない。

## 目的・背景

- 動画拡散Transformerで被写体部分に高解像度トークン、その他に低解像度トークンを使う方式として説明されている。コードと学習・推論手順はRoblox公式GitHubリポジトリに案内されている。

## 収録ファイル

- 14b/ と 1.3b/ の各フォルダに、微調整済みDiTの dit.safetensors、config.json、被写体領域を選ぶhead.safetensors、train_config.json、mixer.safetensorsを収録。Wan2.1の基盤重みはこの配布ページには含まれず、別途必要。

## 実行条件

- 公式コードREADMEではPython >=3.10,<3.15と記載。推論には配布重みのほかWan2.1重みとコード側の依存関係が必要。公式コードのreferenceではCUDA GPUを使うAPIが示され、1.3B版のGPUメモリ値も記載されているが、環境ごとの実行可否は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 重みを取得する例：`hf download Roblox/mpeg-diffusion --include "14b/*" --local-dir mpeg-diffusion-weights`。公式コードをインストール後、Pythonで `from mpeg_diffusion import MPEGPipeline`、`pipe = MPEGPipeline.from_pretrained("mpeg-diffusion-weights/14b", model="14b")` として読み込み、`video, mask = pipe("A gray tabby cat jumps onto a sunny windowsill.", seed=0)`、`pipe.save("cat.mp4")` で生成・保存する。1.3B版はフォルダとmodel引数を1.3bにする。

## 変更履歴

- 2026-12-27: 初回登録
