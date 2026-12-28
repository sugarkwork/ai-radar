---
name: "Pixel32 Bilingual"
genre: "image-gen"
url: "https://huggingface.co/dlwj/pixel32-bilingual"
model: "dlwj/pixel32-bilingual"
license: "apache-2.0"
downloads: 342
likes: 3
created: "2026-11-23"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "品質比較やONNXの一致度はモデルカードに記載された作者側の評価値で、独立した検証結果ではありません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130459917693645171"]
fetched_at: "2026-12-28T21:36:46Z"
---

# Pixel32 Bilingual

## 出来ること

- 英語または簡体字中国語のテキストから、32×32の透過RGBAピクセルアートを生成する画像生成モデル。モデルカードでは、v3 Reflow版を既定として案内し、INT8 ONNXモデルと、英語・中国語向けに枝刈りしたSigLIP-2テキストエンコーダーを掲載しています。

## 目的・背景

- モデルカードによると、v3 ReflowはOKLabとアルファを扱うフローマッチングモデルを、Rectified Flowで4回の推論パスにまとめた構成です。性能比較や品質評価の記述は配布者による報告です。

## 収録ファイル

- モデルカードには、v3_reflow/以下のINT8 ONNX（60.15 MB）、FP16 ONNX、プリセット埋め込み、PyTorch EMA重み、student_manifest.json、およびonnx/siglip2_enzh/以下の英語・中国語向けINT8テキストエンコーダー（133 MB）が記載されています。

## 実行条件

- モデルカードはブラウザー内でONNXとWebGPUを使うクライアント側実行を案内しています。具体的なブラウザー対応範囲や必要なGPU・WebGPU環境の詳細は、確認したカードの記載からは確定できません。

対応言語: 英語および簡体字中国語のプロンプトに対応するとモデルカードに記載。対象はテキストから画像への生成。（出典: https://huggingface.co/dlwj/pixel32-bilingual）
日本語対応: 日本語プロンプト対応の記載は確認できず、不明。英語・簡体字中国語への対応記載だけから非対応とは判断できない。（出典: https://huggingface.co/dlwj/pixel32-bilingual）

## 使い方

- ONNX統合では、SigLIP-2からlast_hidden_stateとpooler_outputを取得し、PixFlow32へ入力します。カードの契約ではテキストエンコーダーにinput_idsのみを渡し、パディングを除くtext_maskはPixFlow32のcross-attentionへ渡すよう指定しています。v3 Reflowの既定設定はMidpoint 2s、合計4回のモデル推論です。

## 変更履歴

- 2026-12-28: 初回登録
