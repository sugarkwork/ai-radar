---
name: "RIFE ncnn Vulkan"
genre: "video-gen"
url: "https://github.com/nihui/rife-ncnn-vulkan"
repo: "nihui/rife-ncnn-vulkan"
stars: 1171
forks: 101
open_issues: 48
size_kb: 445084
language: "C"
created: "2020-11-22"
updated: "2024-01-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/softagencyxyz/status/2136233840314061249"]
fetched_at: "2026-12-25T02:05:57.075370+00:00"
---

# RIFE ncnn Vulkan

## 出来ること

- 2枚の画像から中間フレームを生成し、画像ディレクトリ単位の補間も行える。フレーム数、補間時刻、モデル、GPU、スレッド数を指定できる。READMEではFFmpegを使った動画補間手順も紹介している。

## 目的・背景

- RIFE（Real-Time Intermediate Flow Estimation for Video Frame Interpolation）をncnnで実行するための実装。配布パッケージはバイナリとモデルを含み、CUDAやPyTorchの実行環境を必要としないとREADMEは説明している。

## 依存関係

- 推論にncnnを使用。READMEはWebP処理にlibwebp、Linux/macOSの画像処理にstb、Windowsのディレクトリ列挙にdirentを挙げている。動画処理例ではFFmpegとffprobeを使用する。ソースビルドにはVulkan SDK、Git、CMakeを使用する。

## 実行条件

- READMEはWindows/Linux/macOS向けのIntel/AMD/Nvidia GPU用実行ファイルを案内している。CPU指定は `-g -1`、GPUは `-g` で指定する。エラー時にはGPUドライバー更新を試すよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからOSに合うパッケージを取得して展開する。実行ファイルから2枚の画像を指定する。

```shell
./rife-ncnn-vulkan -0 0.jpg -1 1.jpg -o 01.jpg
```

画像フォルダーを補間する場合は次を使用する。

```shell
./rife-ncnn-vulkan -i input_frames/ -o output_frames/
```

## 変更履歴

- 2026-12-25: 初回登録
