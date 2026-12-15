---
name: "NVIDIA Nemotron 3.5 Super VL 120B A12B GGUF (Unsloth quantizations)"
genre: "model-serving"
url: "https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF"
model: "unsloth/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-GGUF"
license: "other"
downloads: 45556
likes: 80
created: "2026-10-14"
updated: "2026-10-15"
flags: ["unverified"]
risk_notes: "投稿にある「82GB RAMで実行可能」という条件は、確認した公式モデルカード・配布ページでは検証できません。ページ掲載の量子化ファイルは種類により約46.1～132GBで、追加のメモリ要件や実行環境を含む具体的な条件は不明です。投稿の「top-tier performance」も投稿者の評価で、独立測定としては確認していません。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2110753351545843811"]
fetched_at: "2026-12-15T08:25:06.578438+00:00"
---

# NVIDIA Nemotron 3.5 Super VL 120B A12B GGUF (Unsloth quantizations)

## 出来ること

- NVIDIAのモデルカードでは、テキスト・画像・動画を入力しテキストを出力する視覚言語モデルとして説明されています。文書理解、推論、コーディング、ツール利用、動画理解などの用途が記載されています。合計120B、活性パラメータ12Bで、コンテキスト長は最大1Mトークンとされています。これらはモデル提供者による説明です。

## 目的・背景

- NVIDIAの説明では、長時間動作するAIエージェント向けのマルチモーダルモデルです。Unsloth配布ページにはGGUF量子化版が複数掲載されています。投稿者はSuper-VL版について82GB RAMで動作すると述べていますが、そのメモリ条件は確認したモデル資料では裏付けられません。

## 収録ファイル

- Unslothの配布ページにはUD-IQ1_M、UD-IQ2_XXS、UD-IQ2_M、UD-Q2_K_XL、UD-IQ3_XXS、UD-Q3_K_XL、NVFP4、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0などのGGUF量子化ファイルとmmproj-BF16.ggufが掲載されています。ページ表示のファイル容量は量子化によって異なります。

## 実行条件

- 公式のNVIDIAモデルカードは、別のBF16配布物について4×H100または2×GB200の構成例を示しています。この構成をUnsloth GGUFの実行条件として流用できるかは確認できません。UnslothページのGGUF容量だけでは、必要RAM/VRAM、対応ランタイム、速度を確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象のUnsloth配布ページは量子化ファイルを掲載していますが、確認したページ記載からは対象GGUFの実行コマンドや、投稿にある82GB RAM条件の再現手順を特定できません。NVIDIAの公式利用資料には別の提供形態向けのデプロイ用ノートブック案内がありますが、Unsloth GGUFで同一手順が使えることは確認していません。

## 変更履歴

- 2026-12-15: 初回登録
