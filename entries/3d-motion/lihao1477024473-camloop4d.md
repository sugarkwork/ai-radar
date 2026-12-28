---
name: "CamLoop4D"
genre: "3d-motion"
url: "https://github.com/lihao1477024473/CamLoop4D"
repo: "lihao1477024473/CamLoop4D"
license: "MIT"
stars: 1
language: "Python"
created: "2026-04-09"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 27425
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130799669156475219"]
fetched_at: "2026-12-28T07:44:24.959434+00:00"
---

# CamLoop4D

## 出来ること

- テキストまたは画像とカメラ軌道からカメラ制御動画を生成し、その軌道を使って動画から動的な4Dシーンを再構成する構成を提供する。READMEでは軌道をPlücker embeddingで表現し、生成と再構成で共有すると説明している。

## 目的・背景

- 動画生成後にカメラ姿勢を再推定する段階を省き、生成段階で指定したカメラ軌道を再構成段階でも利用する研究プロジェクト。README掲載の定量結果や比較はプロジェクト作者による報告。

## 依存関係

- 生成側はAC3D/CogVideoXまたはSEVA/Stable Virtual Cameraを利用する。再構成側はShape of Motionを基盤とし、PyTorch、cuUML、gsplatなどを含むrequirementsの導入が案内されている。AC3D・SEVAそれぞれの依存導入手順と、SEVAのHugging Faceアクセス要件はREADMEを参照。

## 実行条件

- 再構成環境はPython 3.10のconda環境を作成し、PyTorchとcuUMLのCUDAバージョンに合わせてrequirementsを調整する手順。生成スクリプトはLinux環境向けとREADMEに記載。AC3Dの目安はCogVideoX-2bで約48GB、CogVideoX-5bで約80GBのVRAM。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 生成は `bash run_scripts/vgen.sh ac3d-2b`、`ac3d-5b`、または `seva` を実行する。再構成はREADMEのInstallationに従って環境を作成し、データを用意したうえで `python run_training.py --work-dir <OUTPUT_DIR> data:custom --data.data-dir </path/to/data>` を実行する。生成軌道を再構成へ渡す共有手順はREADMEの「Shared Trajectory Interface」を参照。

## 変更履歴

- 2026-12-28: 初回登録
