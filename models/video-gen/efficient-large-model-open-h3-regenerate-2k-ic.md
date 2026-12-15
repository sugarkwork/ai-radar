---
name: "Open-H3-Regenerate-2K-IC"
genre: "video-gen"
url: "https://huggingface.co/Efficient-Large-Model/Open-H3-Regenerate-2K-IC"
model: "Efficient-Large-Model/Open-H3-Regenerate-2K-IC"
license: "other"
flags: ["unverified"]
risk_notes: "出典上の機能・設定であり、こちらでは実用性や再現性を独立検証していない。配布者は顔・口の動き・文字・レイアウトの維持を説明しているが、維持の程度は未確認。ライセンスはMiniMax H3 Community Licenseで、カードにはEU・英国・韓国・米国が除外地域として記載されている。構成要素ごとに別ライセンスもあるため、利用前にLICENSE・NOTICEと各要素の条件を確認すること。"
downloads: 187936
likes: 80
created: "2026-11-09"
updated: "2026-11-09"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/alacheng/status/2120110469801185767"]
fetched_at: "2026-12-15T07:41:52.286488+00:00"
---

# Open-H3-Regenerate-2K-IC

## 出来ること

- MiniMax-H3の768P（1344×768）ドラフトを1080P、2K（2560×1440）、4K（3840×2160）で再生成するモデル。モデルカードによると、ドラフトをRef2VA transformerの参照動画としてコンテキストに残し、IC LoRAで高解像度版を生成する。顔、口の動き、文字、レイアウトを維持するという説明は配布者の主張で、維持度は独立確認していない。

## 目的・背景

- 低解像度のMiniMax-H3動画を、元の動画を参照させながら高解像度で再生成するためのIC LoRAと推論コードを提供する。公式MiniMax製品ではないとモデルカードに明記されている。

## 収録ファイル

- モデルカード記載: transformer_ref用IC LoRA、HyperFlow 8-step LoRA、LMS Sharp LoRA、latent upsampler、Fast H3 VAE decoder、silent audio latent、MiniMax-H3 Diffusers構成要素（transformer_ref、VAE、Qwen3-VL text encoder、tokenizer、processor、scheduler）、推論・ダウンロード・LoRA統合コード、config.json。base_modelはMiniMaxAI/MiniMax-H3のrevision 42ed227から利用パイプラインに必要な構成要素を収録した複製とされる。

## 実行条件

- モデルカードの例はpipでinfer/requirements.txtを導入し、infer/download.pyでweightsを準備後、torchrun --nproc_per_node 8で推論する構成。カードはtransformerを1、2、4、7、8 GPUに分割可能（FSDP + Ulysses context parallelism）と説明する。提示された標準例は8 GPUだが、必要なVRAM、RAM、OS、依存パッケージのバージョンは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の例: `pip install -r infer/requirements.txt`、`python infer/download.py --out weights`、`cd infer`、`torchrun --nproc_per_node 8 infer.py --weights ../weights --input draft.mp4 --output out.mp4 --caption "..."`。`--resolution`は2k（既定）、1080p、4kを選択可能。`--sampler`はup3（既定・3 steps）、up4（4 steps）、hf8（8 steps）。元ドラフト生成時のMiniMax-H3プロンプトを`--caption`にそのまま渡すか、省略できる。これはモデルカードに記載された手順で、実行・再現確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
