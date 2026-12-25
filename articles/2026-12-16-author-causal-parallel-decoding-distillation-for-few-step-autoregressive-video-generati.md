---
name: "Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation"
genre: "video-gen"
url: "https://arxiv.org/abs/2612.27215"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133558331033940378"]
fetched_at: "2026-12-25T03:25:47.680633+00:00"
---

# Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation

## テーマ

- 自己回帰型の動画生成を少ない拡散ステップで行うための蒸留手法 Causal PDD。長時間生成での映像のずれと、過去フレームを保持する際の注意計算コストを扱う。

## 著者の主張

- 著者らは、因果的な教師のチャンク単位の生成軌跡と、双方向教師の時間窓単位の分布を単一段階で学習する手法を提案。古いフレームのKVを圧縮し、関連する履歴を選択する機構を導入する。テキストからの動画生成、カメラ制御付き画像からの動画生成、深度条件付き動画変換で品質・多様性・長時間の一貫性を評価したと報告している。

## 裏取り・注意点

- arXivのv1と著者所属のNVIDIAのプロジェクトページで手法を照合した。NVIDIAの説明では各チャンクを4ステップで生成し、初期フレームと直近の履歴を非圧縮で保持する。古い履歴は圧縮し、選択器が上位のチャンクを参照する。単一GB300で16 FPSという数値は著者側の報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv v1（2026-12-16）https://arxiv.org/abs/2612.27215
NVIDIA公式プロジェクトページ https://research.nvidia.com/labs/genair/causal-pdd/

## 変更履歴

- 2026-12-25: 初回登録
