---
name: "WinkyUpscaler 2"
genre: "image-gen"
url: "https://github.com/zyromay/WinkyUpscaler-2"
repo: "zyromay/WinkyUpscaler-2"
license: "Apache-2.0"
stars: 42
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 5
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 51543
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値と品質評価はREADME・投稿者の報告で、独立実測ではありません。READMEによれば、ランキングの優位はクリーン画像を縮小したテストに基づき、実写では優位がなく、DRealSRではReal-ESRGAN x4plusが勝つとされています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2137362831926611990"]
fetched_at: "2026-12-28T06:29:30.775985+00:00"
---

# WinkyUpscaler 2

## 出来ること

- 独自のWinkyNetを使って画像を4倍に拡大するFastおよびDetailedモデルを提供。README記載ではDetailedは10.21M、Fastは1.62Mパラメータ。GPUまたはCPUで利用でき、Pythonスクリプト、またはWindowsアプリWinkyに組み込まれたモデルから使う手順が案内されています。

## 目的・背景

- READMEでは、一般向けGPUやx64 CPUでの速度を意識した画像超解像モデルとして説明されています。学習データは77,928枚の640×640ロスレスクロップで、AI生成画像は使用していないと作者が記載しています。

## 依存関係

- READMEのPython導入手順は `pip install -r requirements.txt`。Pythonから使う例ではPyTorchとsafetensorsを読み込みます。

## 実行条件

- Python例は `python upscale.py photo.jpg`（Detailed）または `python upscale.py photo.jpg --model fast`（Fast）。GPUはPyTorchが認識した場合に使用し、大きな画像はタイル処理するとREADMEにあります。WindowsでGPUを使う場合はCUDA対応PyTorchの導入が案内されています。READMEはWinkyアプリを無料のWindowsアプリとして紹介しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリの `requirements.txt` に従って依存関係を導入。2. `python upscale.py photo.jpg` を実行するとDetailedで拡大し、`photo-x4.png` に保存。Fastを使う場合は `python upscale.py photo.jpg --model fast` を実行。

## 変更履歴

- 2026-12-28: 初回登録
