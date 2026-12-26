---
name: "Asuka-FM Air"
genre: "image-gen"
url: "https://huggingface.co/aipracticecafe/asuka-fm-air"
model: "aipracticecafe/asuka-fm-air"
license: "openrail++"
flags: ["unverified"]
risk_notes: "モデルカードが案内するGitHubリポジトリは、README上ではSD 1.5をFlow Matchingで追加学習する別プロジェクトとして説明されており、この配布モデルの実装・再現手順としては照合できない。ベンチマーク値や学習コストは配布者・論文著者の報告で、独立実測や実用・再現性は未確認。"
downloads: 0
likes: 3
created: "2026-10-15"
updated: "2026-11-20"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124082145970790798"]
fetched_at: "2026-12-26T11:52:14.629271+00:00"
---

# Asuka-FM Air

## 出来ること

- テキストから画像を生成するDiffusion Transformerモデル。配布者は256px・512pxでのベンチマーク結果と、推論時のRoPE座標操作による画面のシフト・ズームを説明している。性能値やカメラ操作の効果は配布者の記述であり、ここでは独立検証していない。

## 目的・背景

- 配布者は、SPRINTによる系列の間引き、連続アスペクト比正規化RoPE、潜在表現から画素への適応を組み合わせ、RTX 4090単体での学習を目指したオープンドメイン基盤モデルと説明している。詳細な設計・評価はリンクされたarXiv論文を参照。

## 収録ファイル

- モデルカードによると、256px・512px・実験的な1MPの学習チェックポイントと、画素空間適応チェックポイントを含む。チェックポイントの詳細と要件はモデルカードを確認。

## 実行条件

- モデルカード掲載のDiffusers例は `diffusers`、`transformers`、`accelerate` をインストールし、PyTorchの `bfloat16` とCUDAデバイスで読み込む。Apple端末では `mps` に切り替える例もある。必要VRAMや各チェックポイントの個別要件は明記を確認できず不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では `DiffusionPipeline.from_pretrained("aipracticecafe/asuka-fm-air", dtype=torch.bfloat16, device_map="cuda")` で読み込み、テキストプロンプトを渡して画像を生成する。コード例はモデルカード掲載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-26: 初回登録
