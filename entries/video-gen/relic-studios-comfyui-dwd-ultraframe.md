---
name: "ComfyUI-DWD-UltraFrame"
genre: "video-gen"
url: "https://github.com/Relic-Studios/ComfyUI-DWD-UltraFrame"
repo: "Relic-Studios/ComfyUI-DWD-UltraFrame"
license: "unknown"
flags: ["unverified"]
risk_notes: "実用性と再現性は未確認（unverified）。投稿者およびREADMEは高速化や画質改善を述べているが、記載値の独立検証はしていない。 GitHub APIでライセンスを確認できていません。"
stars: 21
forks: 3
open_issues: 1
size_kb: 23503
language: "Python"
created: "2026-12-06"
updated: "2026-12-09"
archived: false
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/hiwise_aigc/status/2130936940904247586"]
fetched_at: "2026-12-10T12:25:34.788870+00:00"
---

# ComfyUI-DWD-UltraFrame

## 出来ること

- 公式READMEは、MiniMax H3 Ref2VA向けの2.55 GiBアダプターとComfyUIノードパックとして、音声付き動画の生成に対応すると説明しています。対応ワークフローとしてT2V、I2V、F2L、1〜9枚の画像を使うR2Vを挙げています。これらの機能説明と画質・速度に関する主張はREADMEの記述であり、独立した実測結果ではありません。

## 目的・背景

- READMEは、5B Video VAEのデコードを使わずにDiT hidden statesから1080pおよび2Kの音声付き動画をデコードすることを目的として説明しています。READMEはノードパックをstandaloneとし、ComfyUI-piFlowや追加のpipパッケージを必要としないと述べています。

## 依存関係

- README記載の条件はComfyUI v0.46以降です。モデル一式にはMiniMax H3 Ref2VA、テキストエンコーダー、音声VAE、アダプターなどが挙げられています。純粋なT2Vでは5B Video VAEは不要、R2V・I2V・F2LではVideo VAEが必要とREADMEに記載されています。24 GB GPU向けにNVFP4 AWQテキストエンコーダー、32 GB以上向けにINT8テキストエンコーダーを案内しています。

## 実行条件

- READMEはRTX 3090〜5090を対象として挙げ、RTX 3090 24 GBでのT2V例として1080p・124フレームの2+1 Fastがwarm 78.0秒、cold 106.6秒と記載しています。これらはREADMEの提示値で、独立計測ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startでは、ComfyUI v0.46以降で `example_workflows/` 内のJSONワークフローを読み込む方法、またはCLIで `comfy node install comfyui-dwd-ultraframe` を実行する方法を案内しています。CLI導入後、ノードのディレクトリで `python download_models.py --comfy ../.. --all`（32 GB以上向け）または `python download_models.py --comfy ../.. --all --rtx3090`（24 GB向け）を実行してモデルを取得する手順が記載されています。

## 変更履歴

- 2026-12-10: 初回登録
