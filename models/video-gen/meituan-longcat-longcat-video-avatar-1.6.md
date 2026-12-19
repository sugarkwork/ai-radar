---
name: "LongCat-Video-Avatar-1.6"
genre: "video-gen"
url: "https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6"
model: "meituan-longcat/LongCat-Video-Avatar-1.6"
license: "mit"
downloads: 12334
likes: 394
created: "2026-11-13"
updated: "2026-11-13"
flags: []
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2122052767216775640"]
fetched_at: "2026-12-19T19:05:00Z"
---

# LongCat-Video-Avatar-1.6

## 出来ること

- Meituan LongCatのモデルカードは、音声駆動の人物動画生成を目的とし、単一人物・複数人物のアニメーションと動画継続の推論例を掲載。配布者は、リップシンク、顔・身体の動き、長尺生成時の一貫性を改善したと説明している。10分超の動画生成についても配布者の説明であり、独立した動作確認ではない。

## 目的・背景

- LongCat-Video-Avatar 1.5を基にした1.6版として公開。モデルカードは長尺の自己回帰的な動画継続での誤差蓄積を抑えること、推論を最適化することを設計上の改善点として挙げている。カード記載の人手比較評価も配布者による報告。

## 収録ファイル

- モデルカードは配布物にDMDとOPSDのLoRA、任意で使用できるINT8 DiT（base_model_int8）が含まれると記載。Hugging Face上の配布物は約77.6 GBと表示されている。

## 実行条件

- 公式モデルカードのQuick StartではPython 3.10、PyTorch 2.6.0+cu124、torchvision 0.21.0+cu124、torchaudio 2.6.0、FlashAttention 2、リポジトリのrequirements.txtとrequirements_avatar.txt、librosa、ffmpegを案内。例の推論コマンドはtorchrunで2プロセス・context parallel size 2を指定する。FP8利用にはPyTorch・CUDA対応のTransformer Engineが必要で、INT8との同時利用は不可と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQuick Startに従い、公式コードリポジトリをcloneし、記載の依存関係を導入してからhuggingface-cliでLongCat-VideoとLongCat-Video-Avatar-1.6の重みを取得する。単一人物の音声・画像からの動画生成例はrun_demo_avatar_single_audio_to_video.pyにstage_1=ai2v、input_json、checkpoint_dir、model_type=avatar-v1.6、distillation用LoRAを指定してtorchrunで実行する。音声・テキスト入力の例はstage_1=at2v。複数人物向けにはrun_demo_avatar_multi_audio_to_video.pyの例がある。詳しい引数・入力JSONはモデルカードのコマンド例を参照。

## 変更履歴

- 2026-12-19: 初回登録
