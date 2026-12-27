---
name: "MiniMax H3 MPEG-Diffusion 混合解像度派生重み"
genre: "video-gen"
url: "https://huggingface.co/johndpope/MiniMax-H3-MPEG-Diffusion"
model: "johndpope/MiniMax-H3-MPEG-Diffusion"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカード記載のライセンス条件では、米国・英国・韓国・EU域内での利用・再配布は許可されず、年間売上2,000万米ドル超の商用利用にはMiniMaxの書面承認が必要です。適用条件の詳細は同梱NOTICEとライセンス本文を確認してください。"
downloads: 0
likes: 19
created: "2026-11-12"
updated: "2026-11-13"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132023497220145466"]
fetched_at: "2026-12-27T03:11:23.106653+00:00"
---

# MiniMax H3 MPEG-Diffusion 混合解像度派生重み

## 出来ること

- MiniMax H3 DiTで、フレーム全体を低解像度で処理し、選択領域を高解像度トークンで処理する混合解像度動画生成に使う派生重み。モデルカードは、`kv_maps/`と`region_head_v3/`を品質プリセットで使う構成として説明しています。

## 目的・背景

- MPEG-Diffusionの混合解像度方式をMiniMax H3へ移植した研究用重みです。カードによると、H3の全体低解像度処理に対象領域の高解像度処理を組み合わせます。この配布物は論文著者の公式リリースではなく、独立したH3移植です。

## 収録ファイル

- カード記載の主な項目は、K/Vアップマップの`kv_maps/`、領域予測ヘッドの`region_head_v3/`と`region_head/`です。LoRAは未公開と記載されています。

## 実行条件

- MiniMax H3のDiTを対象とします。カードではRTX 5090での結果を報告していますが、必要なGPUメモリや他の環境での実行条件はこの記載からは確定できません。コード・サンプラー・学習手順はカードから別のGitHubリポジトリへ案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードによると、`kv_maps/`は`render --preset quality`またはComfyUIノードの`maps`入力と組み合わせます。具体的な実行手順はリンク先の独立したH3移植リポジトリを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
