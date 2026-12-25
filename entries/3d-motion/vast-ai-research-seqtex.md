---
name: "SeqTex"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/SeqTex"
repo: "VAST-AI-Research/SeqTex"
license: "unknown"
stars: 52
language: "Python"
created: "2025-12-12"
updated: "2025-12-12"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 85153
archived: false
flags: ["unverified"]
risk_notes: "READMEではNVIDIA A100 80GB GPUでテストしたとされ、学習には80GB GPUを8基以上推奨。記載のコマンドや生成品質は独立に検証していない。リポジトリのライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133223128256127123"]
fetched_at: "2026-12-25T21:22:30.845369+00:00"
---

# SeqTex

## 出来ること

- 既存の3DメッシュにUVテクスチャを生成する研究コード。READMEのテスト手順は画像条件付き生成で、`system.use_generated_img_cond=true`を指定するとSDXLによるテキストからの画像条件生成も使えると説明されている。結果には複数視点画像、プロンプト情報、UVテクスチャ等が含まれる。

## 目的・背景

- READMEは、SeqTexを動画シーケンス内でメッシュテクスチャを生成する手法として紹介し、SIGGRAPH Asia 2025 Conference Track掲載を記載している。

## 依存関係

- READMEの環境構築手順はPython 3.10、CUDA Toolkit 11.8、GCC/G++ 11、PyTorch 2.6.0系（cu118）を指定し、続けて`requirements.txt`をインストールする。READMEの謝辞にはMV-Adapter、Wan2.1、SDXL、FLUX、diffusers、Lightningが挙げられている。

## 実行条件

- READMEではNVIDIA A100 80GB GPU 1基でテストしたと記載。学習には80GB GPU 8基以上を推奨し、論文掲載結果は4ノードで1週間学習して得たとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの画像条件付きテスト例: `python launch.py --config configs/test.yaml --test --gpu 0 trainer.num_nodes=1 name="test" tag="test_dtc" data.eval_scene_list=["data/indices/test_one.jsonl"] system.seqtex_transformer_name_or_path=VAST-AI/SeqTex-Transformer`。テキストから画像条件も生成する例では、さらに`system.use_generated_img_cond=true`を指定する。

## 変更履歴

- 2026-12-25: 初回登録
