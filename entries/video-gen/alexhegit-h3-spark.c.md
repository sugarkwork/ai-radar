---
name: "h3-spark.c"
genre: "video-gen"
url: "https://github.com/alexhegit/h3-spark.c"
repo: "alexhegit/h3-spark.c"
license: "MIT"
stars: 5
language: "C"
created: "2026-08-17"
updated: "2026-11-08"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 18
size_kb: 14988
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された速度・品質の数値や生成例は作者側の報告であり、独立した実測としては確認していません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/linlin454136/status/2129085510438236583"]
fetched_at: "2026-12-06T05:35:33.437234+00:00"
---

# h3-spark.c

## 出来ること

- READMEは、NVIDIA DGX Spark（GB10）向けCUDAポートでMiniMax-H3の推論を行い、テキストから動画・音声を生成するT2VA、最初・最後のフレームを指定するFL2VA、参照画像・動画を使うRef2VAを機能として挙げています。これはREADMEに記載された機能説明で、独立した動作検証ではありません。

## 目的・背景

- READMEによると、本プロジェクトはantirez/h3.cを基にしたDGX Spark（GB10）向けCUDA移植版です。元プロジェクトと同じCLI・モデルスタックを使うと説明しています。

## 依存関係

- READMEの記載では、公式BF16チェックポイント（MiniMax-H3/。FL2VA/*を含み、Ref2VA/*は任意）、FFmpeg/FFprobe、ICU（libicu-dev）、ビルドツール、nvccが必要です。

## 実行条件

- READMEはDGX Spark、またはGB10クラスGPUを備えたLinuxとCUDA 12.xを要件として記載しています。チェックポイントを含む実環境での実行は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのビルド例：`git clone https://github.com/alexhegit/h3-spark.c.git`、`cd h3-spark.c`、`make -f Makefile.linux -j$(nproc) h3`。生成例は`./h3 --profile -d /path/to/MiniMax-H3 -p "A red fox walks through fresh snow in a pine forest. Medium tracking shot, natural winter light, realistic fur, soft footsteps and wind." --width 512 --height 512 --frames 22 --steps 20 --layers 45 --reuse 2 -o outputs/fox-fast.mp4`です。コマンドはREADMEからの転記で、実行結果は未確認です。

## 変更履歴

- 2026-12-06: 初回登録
