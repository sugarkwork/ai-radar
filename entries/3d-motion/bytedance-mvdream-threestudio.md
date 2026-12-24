---
name: "MVDream-threestudio"
genre: "3d-motion"
url: "https://github.com/bytedance/MVDream-threestudio"
repo: "bytedance/MVDream-threestudio"
license: "Apache-2.0"
stars: 546
language: "Python"
created: "2023-10-03"
updated: "2024-05-13"
forks: 39
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16668
archived: true
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133804460971598173"]
fetched_at: "2026-12-24T13:16:00.830550+00:00"
---

# MVDream-threestudio

## 出来ること

- threestudioを基盤に、MVDreamを用いたSDSによるテキスト条件付き3D生成を実行できます。READMEにはsoft-shadingなしの省メモリ・高速設定と、論文で使用したsoft-shading設定が案内されています。作者は大きなCFG guidanceで生じるテクスチャの過飽和を緩和するrescale調整を説明し、一部ケースでは浮遊ノイズやOOMにつながるため値をさらに下げる対処も記載しています。これらはREADMEでの説明で、独立した実機検証ではありません。

## 目的・背景

- 複数視点の拡散モデルMVDreamをthreestudioのSDS・3D生成に利用するコードです。READMEによれば、このリポジトリはthreestudioからフォークされており、拡散モデル本体と2D画像生成は別のMVDreamリポジトリで提供されています。

## 依存関係

- READMEに記載された導入要件は、NVIDIA GPU（VRAM 20GB以上）、CUDA、Python 3.8以上、PyTorch 1.12以上、requirements.txtの依存パッケージです。CUDA拡張のコンパイル高速化用ninjaは任意・推奨です。MVDreamを別途extern/MVDreamへcloneしてeditable installします。

## 実行条件

- READMEはNVIDIA GPUとVRAM 20GB以上を必須とし、soft-shading設定では法線計算のため多くの場合A100が必要と説明しています。作者がテストしたPyTorch環境としてtorch 1.12.1+cu113とtorch 2.0.0+cu118が挙げられています。実行環境での動作や再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順に従ってCUDA、Python 3.8以上、PyTorch 1.12以上とrequirements.txtの依存関係を用意します。
2. MVDreamを`extern/MVDream`にcloneし、`pip install -e extern/MVDream`を実行します。
3. 省メモリ設定で生成する場合は、リポジトリ直下で `python launch.py --config configs/mvdream-sd21.yaml --train --gpu 0 system.prompt_processor.prompt="an astronaut riding a horse"` を実行します。soft-shading設定は`configs/mvdream-sd21-shading.yaml`を指定します。

## 変更履歴

- 2026-12-24: 初回登録
