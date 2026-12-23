---
name: "NanoRelive"
genre: "3d-motion"
url: "https://github.com/fanegg/NanoRelive"
flags: ["unverified"]
risk_notes: "コードはApache-2.0。投稿が述べる重みの非商用条件は添付READMEの範囲では確認できない。重みの利用条件は不明。"
repo: "fanegg/NanoRelive"
stars: 33
forks: 2
open_issues: 0
size_kb: 56464
language: "Python"
created: "2026-12-16"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135254486692385028"]
fetched_at: "2026-12-23T22:49:15.304935+00:00"
---

# NanoRelive

## 出来ること

- READMEによると、動画から編集可能な4D Gaussianシーンを構築し、撮影後に視点と再生時刻を独立して変更できる。ブラウザビューアには録画、物体編集、MP4出力の案内がある。デモの出力は無音の832×480動画。

## 目的・背景

- 撮影済み動画を新しいカメラ経路で再生し、動作を静止させた状態で視点を移動する用途を想定。READMEには猫の跳躍や新聞の編集例が掲載されている。

## 依存関係

- Git、curl、C++コンパイラ、CUDA toolkit（nvcc）、PyTorch 2.5.1、torchvision 0.20.1、torchaudio 2.5.1。動画再生にはscene builderとfull video refinerの重み（7.01 GB）、Wan 2.1 tiny autoencoder（23 MB）を取得する。

## 実行条件

- READMEの動画再生手順はLinux、Python 3.11、CUDA 12.4、BF16対応NVIDIA GPUを使用。初回はgsplat CUDA拡張のコンパイルが必要になる場合がある。長い動画ほどGPUメモリを消費する。ビューアにはWebGPU対応ブラウザが必要。幾何再構成のみCPU用手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。実用・再現性は未確認。

```bash
git clone https://github.com/fanegg/NanoRelive.git
cd NanoRelive
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install torch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu124
python -m pip install '.[demo]'
hf download faneggg/NanoRelive scene_builder.safetensors generator.safetensors weights.json --revision 7dee3a654752066db21329171c507008f9954d54 --local-dir weights
curl -fL https://raw.githubusercontent.com/madebyollin/taehv/1a88a7dcafa06f46866661c0d687654aafa5521b/taew2_1.pth -o weights/taew2_1.pth
python -m nanorelive.demo examples/two-cats.mp4 --weights weights --output replay.mp4
```

ビューアは `python -m nanorelive.viewer --weights weights` で起動し、表示されたアドレスをWebGPU対応ブラウザで開く。ドラッグで視点を変更し、Spaceで一時停止する。

## 変更履歴

- 2026-12-23: 初回登録
