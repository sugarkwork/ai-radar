---
name: "MatAnyone-E Fast Studio"
genre: "video-gen"
url: "https://github.com/filliptm/matanyone-e-fast-studio"
repo: "filliptm/matanyone-e-fast-studio"
license: "unknown"
stars: 21
language: "Python"
created: "2026-12-08"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 28
size_kb: 18122
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度・VRAM・画質値は作者が記載したベンチマークで、独立検証は未確認。記載条件はNVIDIA RTX PRO 6000 Blackwell Max-Q（96 GB）、Python 3.12、PyTorch 2.11+cu128、triton-windows 3.9.0。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2130506974186147983"]
fetched_at: "2026-12-28T20:13:09.048122+00:00"
---

# MatAnyone-E Fast Studio

## 出来ること

- MatAnyone-Eを使った動画マッティング用のWeb UI。動画のドラッグ＆ドロップ、SAM2.1-hiera-smallによる先頭フレームのクリック式マスク指定、処理進捗・FPS表示、3種類の処理プロファイル、RGBAプレビュー、VRAM解放をREADMEで説明している。透過WebM VP9 AlphaまたはProRes 4444への書き出し機能も記載。

## 目的・背景

- READMEは、Windows上でのMatAnyone-E処理を高速化し、VRAM使用量を抑える実装として説明している。Triton/Inductorのtorch.compile、NHWC FP16、永続GPUワーカースレッド、非同期NVENCなどを採用したと作者が記載。ベンチマークは作者による報告で、独立検証は未確認。

## 依存関係

- README記載: Python 3.12、CUDA 12.8向けPyTorch・torchvision、triton-windows（3.3.0以上）、requirements.txt内のStudio/model依存関係。初回起動時にmatanyone_e.pth（約120 MB）とfacebook/sam2.1-hiera-smallの重みを自動取得する。

## 実行条件

- READMEのベンチマーク条件はNVIDIA RTX PRO 6000 Blackwell Max-Q（96 GB、SM120）、Python 3.12、PyTorch 2.11+cu128、triton-windows 3.9.0。QuickstartはWindows PowerShellを使う手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHubリポジトリをcloneし、WindowsでPython仮想環境を作成・有効化する。CUDA 12.8向けPyTorchとtorchvision、triton-windowsを入れ、requirements.txtの依存関係と`pip install -e . --no-deps`を実行してから`start_ui.ps1`で起動する。

## 変更履歴

- 2026-12-28: 初回登録
