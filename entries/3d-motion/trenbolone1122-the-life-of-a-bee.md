---
name: "The Life of a Bee"
genre: "3d-motion"
url: "https://github.com/trenbolone1122/the-life-of-a-bee"
repo: "trenbolone1122/the-life-of-a-bee"
license: "unknown"
stars: 24
language: "C++"
created: "2026-12-26"
updated: "2026-12-26"
forks: 7
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 28803
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは不明。READMEにある手順や説明の実用性は独立に検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2136970963732640180"]
fetched_at: "2026-12-27T10:16:06.349023+00:00"
---

# The Life of a Bee

## 出来ること

- C++、CUDA、NVIDIA OptiXを使って、ミツバチを題材にした78秒のアニメーション短編を制作するプロジェクト。READMEでは13ショット、4,680フレーム、1920×1080、60 fpsの作品として説明されている。翼のリグはシャッター時間内の複数位置をサンプリングすると記載されている。

## 目的・背景

- ミツバチや巣、森、草地、花をコードで構築し、短編映像をレンダリングする。READMEによると、キャラクターメッシュや映像プレートは取り込まず、これらの要素を同一のミリメートル単位の座標系で生成する。

## 依存関係

- README記載の制作環境はx86-64 Linux、GCC（C++17・OpenMP）、GNU Make、CUDA 13.2、OptiX 9.1ヘッダー。NVIDIAドライバー、対応するOptiXランタイムとデノイザーデータは外部依存。編集と音声にはFFmpeg、ffprobeが必要で、libx264、AAC、libmp3lameを有効にすると記載されている。

## 実行条件

- READMEではOptiX 9.1ヘッダーを`optix-dev/include/`に置くか、`OPTIX`で`optix.h`を含むディレクトリを指定する手順を案内。例ではRTX 4090に`ARCH=sm_89`、RTX PRO 6000 Blackwellに`ARCH=sm_120`を指定する。全編レンダリングには少なくとも35 GBの一時領域と、大きなホスト・GPUメモリが必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`python3 -m venv .venv`、仮想環境を有効化し、`python -m pip install -r requirements.txt`を実行。続けて`make -j4 CUDA=/usr/local/cuda-13.2 ARCH=sm_89 smoke honey`、`./launch.sh ./smoke`、`./honey list`を実行し、単一フレームの例として`SNOW_CURVE=0 ./launch.sh ./honey 960 540 16 output/test 2577`を実行する。プレビュー生成例は`python3 monitor.py output/test output/preview.jpg --width 960 --cols 1`。全編では`./finish.sh {0..12}`の後に`./finish.sh assemble`を実行する手順が示されている。

## 変更履歴

- 2026-12-27: 初回登録
