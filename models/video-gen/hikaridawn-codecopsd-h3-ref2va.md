---
name: "CodecOPSD-H3-Ref2VA"
genre: "video-gen"
url: "https://huggingface.co/HikariDawn/CodecOPSD-H3-Ref2VA"
model: "HikariDawn/CodecOPSD-H3-Ref2VA"
license: "other"
downloads: 38878
likes: 248
created: "2026-11-23"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "速度向上と画質維持は提供者による報告で、独立した実機検証ではありません。元投稿のpi-H3 2ステップ480pからPika 6ステップ720pへ進むワークフロー、および参照動画ありのときに効果が大きく、参照画像のみではほぼ効果がないという比較も投稿者の報告です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/eternityspring/status/2129884345217290562"]
fetched_at: "2026-12-15T07:36:33.306846+00:00"
---

# CodecOPSD-H3-Ref2VA

## 出来ること

- MiniMax-H3 Ref2VAの参照動画生成向けLoRA。参照画像・動画から冗長な条件トークンを動画コーデックで間引き、保持したトークンで学習したLoRAを使う構成です。モデルカードは条件トークンを平均約70%削減、ノイズ除去処理を平均1.87倍高速化し、条件数が多い場合は最大8.4倍高速化と報告しています。これらは提供者の報告値です。

## 目的・背景

- 参照画像や動画を入力トークン列に追加する方式では、参照素材が増えるほど条件トークンの計算コストが増えます。CodecOPSDは動画コーデックによる冗長トークンの削減と、on-policy self-distillationによるLoRA学習を組み合わせる手法です。

## 収録ファイル

- MiniMax-H3 Ref2VA用CodecOPSD LoRA。モデルカードから作者の公式CodecOPSDリポジトリ、デモおよびモデルの重みに案内されています。

## 実行条件

- 作者の公式リポジトリのREADMEでは、通常構成はLinux x86_64、Python 3.12、NVIDIA GPU 80 GB以上を案内し、12〜32 GB GPU向けの最適化構成も別途記載しています。依存関係にはPyTorch 2.8、diffusers 0.43、transformers 5.14.1が示されています。READMEの実行条件はリポジトリ全体の案内であり、このモデル単体の独立した動作確認を示すものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の公式リポジトリREADMEにある推論例: `python inference/generate.py minimax_h3_ref2va --example dog_frisbee`。独自入力ではプロンプトファイルと参照素材を指定し、例として `python inference/generate.py minimax_h3_ref2va --prompt-file prompt.txt --reference man.jpg --reference street.jpg --reference camera.mp4 --out out.mp4` を実行します。READMEは画像・動画がプロンプト内の参照順に対応すると説明しています。元投稿者は別途、pi-H3の2ステップ480pで確認後、Pikaの6ステップ720pで最終動画を生成するワークフローも共有しています。

## 変更履歴

- 2026-12-15: 初回登録
