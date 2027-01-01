---
name: "DEYES"
genre: "other"
url: "https://github.com/vibe007/DEYES"
repo: "vibe007/DEYES"
stars: 24
forks: 0
open_issues: 0
size_kb: 559
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2139059083340652966"]
fetched_at: "2027-01-01T22:11:55.367837+00:00"
---

# DEYES

## 出来ること

- ノイズ画像、深度、法線、アルベドからフィルターカーネルを予測し、Monte Carloレンダリングをデノイズする。defaultモデルは前後フレームを参照し、interactiveモデルは前フレームの出力を使う。Blenderのレンダーパスから入力を作るデモも含む。

## 目的・背景

- READMEでは、連続フレームを使うdefaultモデルと、未来フレームを待たずに処理するinteractiveモデルの2種類を案内している。

## 依存関係

- 推論と学習にはREADME記載の`requirements.txt`、INT8には追加で`requirements-int8.txt`を使う。モデル重みはHugging FaceまたはBoxから取得する手順が記載されている。学習にはNoisebaseのデータが必要。

## 実行条件

- Python 3.11。学習と最高速実行にはCUDA 12.8対応のNVIDIA GPUが必要。BlenderデモはBlender 4.5 LTSまたは5.2 LTSで実行でき、MシリーズMacにも対応するとREADMEに記載されている。GPUなしでは低速になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係を入れて`bash scripts/download_weights.sh`を実行し、`python scripts/smoke_test.py --ckpt weights/deyes_default.pt --amp bf16`で確認する。独自レンダーは`deyes.denoiser.Denoiser`を読み込み、`den.denoise_sequence(frames, spp=4, render_hw=(H, W))`を使う。BlenderデモはREADMEの`make_scene.py`、`render.py`、`compare.py`のコマンドを順に実行する。

## 変更履歴

- 2027-01-01: 初回登録
