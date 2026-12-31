---
name: "ComfyUI-H3-ReTime"
genre: "video-gen"
url: "https://github.com/Alex240z/ComfyUI-H3-ReTime"
repo: "Alex240z/ComfyUI-H3-ReTime"
license: "MIT"
stars: 22
language: "Python"
created: "2026-11-26"
updated: "2026-11-26"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 58
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・GPUメモリ目安・画質上の説明は作者の記述で、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2125885007516590390"]
fetched_at: "2026-12-31T07:33:26.522920+00:00"
---

# ComfyUI-H3-ReTime

## 出来ること

- MiniMax H3向けComfyUIカスタムノード群。READMEによると、各ピクセルフレームを個別にVAEエンコードし、フレーム単位のRoPE retimingを適用したローリングウィンドウ処理を1回のSamplerCustomAdvancedパスで行い、最後にまとめてデコードする。チャンク境界や前後のコンテキスト、チャンクごとのdenoise、conditioning分割を設定できる。時間方向のちらつきを抑えるTemporal Stabilizerも含む。これらの機能・効果はREADMEにおける作者の説明。

## 目的・背景

- 通常のMiniMax H3 latentでは複数のピクセルフレームが5 latent framesにまとめられる構成に対し、各フレームを個別に扱うことで、フレーム単位の時間制御やチャンク単位の処理を行うことを目的としている（READMEの説明）。

## 依存関係

- ComfyUI、MiniMax H3モデル、専用LoRA「H3-Re-Time-v1.safetensors」が必要。音声同期には任意でVAEEncodeAudioとLTXVConcatAVLatentを利用できる。

## 実行条件

- READMEはminimax_h3_image_vae_fp16.safetensorsを推奨し、batch_size=0で8〜32 GB GPU向けにVRAMを考慮した自動バッチ選択を行うと説明している。OSや必須GPU条件の明記はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/にコピーまたはcloneし、ComfyUIを再起動する。2. 専用LoRAをHugging Faceから取得し、ComfyUI/models/loras/に置いてMiniMax H3モデルとstrength 1.0で読み込む。3. H3-Re-Time-WF.jsonをComfyUIにドラッグしてサンプルworkflowを開く。

## 変更履歴

- 2026-12-31: 初回登録
