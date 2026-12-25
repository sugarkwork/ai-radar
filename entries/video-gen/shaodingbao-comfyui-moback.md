---
name: "ComfyUI-MoBack"
genre: "video-gen"
url: "https://github.com/ShaoDingBao/ComfyUI-MoBack"
repo: "ShaoDingBao/ComfyUI-MoBack"
stars: 122
forks: 5
open_issues: 0
size_kb: 771
language: "Python"
created: "2026-12-10"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/TheArthiAI/status/2133589605589164118"]
fetched_at: "2026-12-25T02:06:23.895130+00:00"
---

# ComfyUI-MoBack

## 出来ること

- READMEによると、MoBack-Turbo Video Edit はテキスト、背景参照画像、編集済みキーフレームを使って動画背景を置換する。マスク不要と説明され、テキスト方式では被写体の再照明も行う。Task Aはテキスト、Task Bは背景画像1～3枚、Task Cは編集済みキーフレーム1～3枚を使用する。

## 目的・背景

- ComfyUI内で動画背景の差し替えと被写体の照明調整を行うためのカスタムノード。READMEでは4ステップの編集処理を説明し、VIDEOとIMAGEの入出力、アンカーフレーム抽出、CPUキャッシュ解放用ノードも紹介している。

## 依存関係

- MoBack-Turboのhigh/low重みを同じ精度で1組、query_ema.safetensors、query_contract.json、Qwen3-VL-8B-Instruct、Wan 2.1 VAEが必要。FP8推奨、BF16も選択可能。Python依存パッケージはrequirements.txtから導入する。

## 実行条件

- READMEはLinuxとWindowsに対応すると記載。著者のLinux試験環境はRTX 4090 24 GB、ComfyUI 0.48.0、Manager 4.6、Python 3.10、PyTorch 2.7.1+cu126、Transformers 4.57.6。推奨VRAMはresidentが80 GB以上、offload_ditが48～79 GB、low_vramが24～47 GB、ultra_low_vramが12～23 GB。最小区分ではFP8を推奨している。FP8のDiT重みは約16.6 GB×2、BF16は約30.7 GB×2。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerでcomfyui-mobackを検索し、1.0.1以降をインストールする。READMEの配置図に従って重みを配置し、ComfyUIを再起動する。example_workflowsのTask Aをキャンバスに読み込み、Load Videoで動画を指定してRunを押す。既定の出力はoutput/video/の49フレーム。手動導入ではComfyUIのPython環境でリポジトリをcustom_nodes/にcloneし、requirements.txtをpipでインストールする。

## 変更履歴

- 2026-12-25: 初回登録
