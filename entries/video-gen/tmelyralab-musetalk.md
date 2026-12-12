---
name: "MuseTalk"
genre: "video-gen"
url: "https://github.com/TMElyralab/MuseTalk"
repo: "TMElyralab/MuseTalk"
license: "MIT"
language: "Python"
created: "2024-03-26"
updated: "2026-11-30"
forks: 1059
open_issues: 182
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 26272
archived: false
stars: 7204
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:45:15.831316+00:00"
---

# MuseTalk

## 出来ること

- 公式READMEはMuseTalkを音声駆動のリップシンクモデルと説明している。入力音声に合わせて顔領域（256×256）を編集し、中国語・英語・日本語などの音声に対応すると記載。Tesla V100で30fps超のリアルタイム推論をサポートするとREADMEは述べている。これらはREADME上の説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- MuseTalkは、凍結VAEで符号化した画像と、凍結したwhisper-tinyで符号化した音声を使い、Stable Diffusion v1.4のUNetに類似した生成ネットワークで潜在空間のインペインティングを行う。READMEによれば、拡散モデルではなく単一ステップで処理する。

## 依存関係

- READMEの導入手順ではPython 3.10、CUDA 11.7を推奨し、PyTorch 2.0.1、requirements.txt内のパッケージ、openmim、mmengine、mmcv 2.0.1、mmdet 3.1.0、mmpose 1.1.0、およびFFmpegを使用する。PyTorchの例ではCUDA 11.8向けのpipまたはcondaコマンドを提示している。

## 実行条件

- READMEはPython 3.10とCUDA 11.7を推奨している。重みは配布スクリプトまたは手動で取得し、MuseTalk本体に加えてVAE、whisper-tiny、DWPose、SyncNet、face-parse-bisent、ResNet18等の重みをmodels配下に配置するよう案内している。Tesla V100で30fps超という性能値はREADME記載の主張。

対応言語: 音声入力を用いたリップシンクについて、中国語・英語・日本語などに対応するとREADMEに記載。モデル版や設定別の言語条件はREADMEの提示範囲では特定されていない。（出典: https://github.com/TMElyralab/MuseTalk）
日本語対応: 音声入力を用いたリップシンクで日本語を含む複数言語に対応するとREADMEに記載。詳細なモデル版・設定条件は不明。（出典: https://github.com/TMElyralab/MuseTalk）

## 最短手順

- 公式READMEの手順概要：① `conda create -n MuseTalk python==3.10` と `conda activate MuseTalk` で環境を作る。② README記載のpipまたはcondaコマンドでPyTorch 2.0.1を導入する。③ `pip install -r requirements.txt` を実行し、openmim、mmengine、mmcv==2.0.1、mmdet==3.1.0、mmpose==1.1.0を導入する。④ FFmpegを用意し、LinuxではFFMPEG_PATHを設定、WindowsではffmpegのbinディレクトリをPATHに追加する。⑤ `sh ./download_weights.sh`（Linux）または `download_weights.bat`（Windows）を実行するか、README記載の配布先から重みを取得してmodels配下に配置する。

## 変更履歴

- 2026-12-12: 初回登録
