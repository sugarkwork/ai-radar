---
name: "MPEG Diffusion: Mixed-Resolution Video Generation"
genre: "video-gen"
url: "https://github.com/Roblox/MPEG-Diffusion"
repo: "Roblox/MPEG-Diffusion"
license: "Apache-2.0"
stars: 45
language: "Python"
created: "2026-10-29"
updated: "2026-12-03"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 151
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成時間・GPU要件は作者の記載で、独立した実測ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132038728281362492"]
fetched_at: "2026-12-27T01:37:32.885009+00:00"
---

# MPEG Diffusion: Mixed-Resolution Video Generation

## 出来ること

- Wan2.1-T2V-14Bを704×1280（低解像度側352×640）、Wan2.1-T2V-1.3Bを480×832（低解像度側240×416）で扱う混合解像度の動画生成を実装。推論は学習済みDiT、head、mixerチェックポイントを使い、単一GPUで動画を生成する手順がREADMEにあります。

## 目的・背景

- 被写体領域には高解像度トークン、その他の領域には低解像度トークンを割り当て、解像度間のK/V投影とlatent mixerで統合する手法です。

## 依存関係

- README記載の主な依存・モデルはPython 3.10以上3.15未満、Wan2.1、LPIPSバックボーン、mixed-res-dit由来のリサイザーチェックポイントです。全DiT学習と被写体ラベル付けにはDeepSpeedおよびラベリングモデル（約17 GB）が必要とされています。

## 実行条件

- READMEでは14Bモデルの全学習（TUNE=full）はDeepSpeed ZeRO-2で183 GB GPUを最低4基、LoRA学習はGPU 2基で実行可能と記載。推論は単一GPUと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推論例では、Hugging Faceから14bまたは1.3bの重みを取得し、`bash scripts/6_inference.sh --dit_ckpt <step 4 checkpoint> --head <step 5 head> --mixer <step 3 mixer> --prompt "..."`を実行します。Pythonでは`MPEGPipeline.from_pretrained("weights/14b", model="14b")`で読み込み、プロンプトを渡して生成し、`pipe.save(...)`で保存する例があります。

## 変更履歴

- 2026-12-27: 初回登録
