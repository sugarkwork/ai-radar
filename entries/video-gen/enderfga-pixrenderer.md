---
name: "PixRenderer"
genre: "video-gen"
url: "https://github.com/Enderfga/PixRenderer"
repo: "Enderfga/PixRenderer"
license: "Apache-2.0"
stars: 63
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 24384
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能比較・品質効果は独立検証されていない。ComfyUIの詳細な依存関係・実行条件は添付READMEでは確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136548281870106965"]
fetched_at: "2026-12-25T23:01:49.588217+00:00"
---

# PixRenderer

## 出来ること

- 灰色のブロックアウト、セマンティックマップ、深度、線画、点群、スケルトン、ボディメッシュなどの構造動画を、プロンプトと任意の画像で指定した見た目の動画に変換する。12フレーム単位で出力するストリーミング方式に対応。READMEではComfyUI向けに3つのノードが案内されている。

## 目的・背景

- ゲームエンジンやエージェントから届く構造動画を、構造が生成されている途中から完成動画へレンダリングする用途として説明されている。

## 依存関係

- READMEのクイックスタートはリポジトリをcloneし、`pip install -e .`を実行する。推論時にVAEを使わず、Wan2.2-TI2V-5Bを基盤とするモデルと説明されている。

## 実行条件

- CUDA GPUが必要で、メモリは24 GB、オフラインモデルでは32 GBとREADMEに記載。初回実行時にPixRendererの重み10 GBとWan2.2-TI2V-5Bのテキストエンコーダー11 GBをダウンロードする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/Enderfga/PixRenderer && cd PixRenderer`、`pip install -e .`の後、`python scripts/render.py --structure examples/coast/structure.mp4 --first-frame examples/coast/morning.jpg --prompt examples/coast/morning.txt --seed 13 --out render.mp4`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
