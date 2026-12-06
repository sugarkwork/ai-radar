---
name: "ComfyUI Quantization Bench community kit"
genre: "eval"
url: "https://github.com/LSDJesus/comfyui-quant-bench"
repo: "LSDJesus/comfyui-quant-bench"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 38
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク手順、必要環境、配布モデルの容量、計測・結果提出方法は独立検証していない。計測値の再現性や比較可能性も未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/ai_hakase_/status/2120834917114290401"]
fetched_at: "2026-12-06T21:19:19.970522+00:00"
---

# ComfyUI Quantization Bench community kit

## 出来ること

- READMEによると、Anima、Z-Image、MOSS-Image、Krea 2、SDXL/Illustriousの各モデルファミリーについて、利用可能な量子化形式とbf16原版を読み込み、ウォームアップ後に1024×1024画像を1枚生成して時間、モデルのGPU搭載量、ステップごとの精度チェックを記録する。READMEはComfyUIとPyTorch/CUDAの版を公開済み計測値と揃えるとしている。これらの機能・比較可能性はREADMEの説明であり、独立検証していない。

## 目的・背景

- READMEは、利用者自身のNVIDIA GPUでベンチマークを実行して結果を提出し、GPU別の結果を公開ページに追加するためのコミュニティキットと説明している。特に未計測のRTX 40シリーズの結果を求めている。

## 依存関係

- README記載の実行構成はDocker上のstock ComfyUIで、ComfyUI bb878b9ee、torch 2.12.0、CUDA 13.0に固定。LinuxではDockerとNVIDIA Container Toolkit、Windows 11ではWSL2バックエンドのDocker DesktopとUbuntu WSLが必要とされる。

## 実行条件

- README記載の条件はNVIDIA GPU、ドライバー580以上、LinuxまたはWindows 11 + WSL2。全モデルを24 GBカードで取得する場合のディスク容量は約230 GB、システムRAMは32 GB以上が推奨。実行中はPCをできるだけアイドル状態にするよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone https://github.com/LSDJesus/comfyui-quant-bench`、`cd comfyui-quant-bench`、`./run.sh`。WindowsではUbuntu WSL端末のWSLホーム内で実行する。対象ファミリーを絞る場合は例として`./run.sh --families zimage,sdxl`。実行後、`results/qbench-<your card>.zip`を結果フォームに提出し、モデルを削除する場合は`./run.sh --clean`を実行する。

## 変更履歴

- 2026-12-06: 初回登録
