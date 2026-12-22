---
name: "3DGRUT"
genre: "other"
url: "https://github.com/nv-tlabs/3dgrut"
repo: "nv-tlabs/3dgrut"
stars: 2555
forks: 295
open_issues: 68
size_kb: 55934
language: "Python"
created: "2025-03-20"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 4
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135045131971826003"]
fetched_at: "2026-12-21T23:03:40.362279+00:00"
---

# 3DGRUT

## 出来ること

- 公式READMEによると、このリポジトリは3D Gaussian Ray Tracing（3DGRT）と3D Gaussian Unscented Transform（3DGUT）の公式実装を提供する。3DGRTはボリュームGaussian粒子をレイトレーシングし、rolling shutterなど時間依存の歪んだカメラ、および反射・屈折・影に必要な二次レイを扱う。READMEは、3DGRTには専用のレイトレーシングハードウェアが必要で、3DGSより遅いと説明している。3DGUTはラスタライズ方式で歪んだカメラを扱い、3DGRUTは一次レイをラスタライズ、二次レイをレイトレーシングするハイブリッド方式。

## 目的・背景

- READMEの説明では、3DGRTのレイトレーシング表現と3DGUTのラスタライズ表現を組み合わせ、性能と柔軟性を両立することを狙う。投稿文の「3DGRUTがGaussian splattingを置き換える」という表現はREADMEの説明と異なるため採用せず、各方式の違いを記載した。

## 依存関係

- README記載の導入要件はuv、CUDA Toolkit、Playground利用時のOpenGL headers（Linux）。LinuxとWindowsをUVインストールスクリプト経由でサポートするとある。3DGRTの良好な性能にはNVIDIA GPUのRT coresを推奨。

## 実行条件

- READMEはCUDA 11.8、12.4、12.6、12.8（既定）、13.0（実験的）を記載。Linuxでは既存のシステムCUDA、conda管理CUDA、またはvenv内へのローカルCUDA導入を選べる。Windowsの前提条件としてuv、CUDA Toolkit、Visual Studio Build Tools 2019以降のC++ワークロードを記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のLinux向けUV手順：`git clone --recursive https://github.com/nv-tlabs/3dgrut.git`、`cd 3dgrut`。システムCUDAを使う場合は`./install_env_uv.sh`を実行し、`source .venv/bin/activate`で仮想環境を有効化する。CUDAをvenv内に導入する場合は、対応する`CUDA_VERSION`と`FORCE_LOCAL_CUDA=1`を設定して`./scripts/create_venv_cuda.sh`を実行後、仮想環境を有効化し`./install_env_uv.sh`を実行する。READMEは初回のローカルCUDA導入に約4 GBのダウンロードが必要と記載。

## 変更履歴

- 2026-12-22: 初回登録
