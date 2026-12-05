---
name: "Yume: An Interactive World Generation Model"
genre: "video-gen"
url: "https://github.com/stdstu12/YUME"
repo: "stdstu12/YUME"
license: "Apache-2.0"
stars: 689
language: "Python"
created: "2025-07-14"
updated: "2026-01-14"
forks: 44
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 31150
archived: false
flags: ["unverified"]
risk_notes: "READMEはWindowsでのYume-5B Web DemoについてRTX 4090 Laptop GPU（16GB）でのテストと最低16GB VRAMを推奨し、学習には16台以上のA100 GPUが必要としている。これらはREADME記載の条件であり、独立した実機検証ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:31:22.124448+00:00"
---

# Yume: An Interactive World Generation Model

> 出典の確認日時: 2026-11-24 00:30 UTC ～ 2026-11-24 00:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- テキスト、画像、動画を入力にしたインタラクティブな世界生成を目指すプロジェクト。READMEには、画像からの動画生成、テキスト条件付き動画生成、長尺動画生成、動画DiTの学習・蒸留、実世界のカメラ軌跡をキーボード操作へ変換するデータセット処理コードが記載されている。5Bモデルによるテキストから動画生成では、重みを配置し、`args.T2V`を有効にして`args.prompt`に入力文を指定する。

## 目的・背景

- READMEでは、インタラクティブで現実的かつ動的な世界を作る長期プロジェクトと説明している。Yume-1.0については、データ、学習・推論コード、重みを含むオープンソース公開と記載。Yume-5B-720PおよびYume-1.5の公開も案内している。

## 依存関係

- README記載の導入手順はPython環境で`./env_setup.sh fastvideo`を実行し、`pip install -r requirements.txt`を実行すること。ソースを変更した後は`pip install .`を再実行するか、変更ファイルを仮想環境へコピーする手順が示されている。

## 実行条件

- READMEではPython 3.10.0、CUDA 12.1、A100でコードをテストしたと記載。Windows向けのワンクリックWeb DemoはRTX 4090 Laptop GPU（16GB）で動作確認済みと作者が報告し、最低16GB VRAMを推奨している。学習には最低16台のA100 GPUが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 推論では、利用するモデルの重みをREADME指定の配置先に置き、用途に応じたスクリプトを実行する。画像からの動画生成は`bash scripts/inference/sample_jpg.sh`、検証データからの生成は`bash scripts/inference/sample.sh`、5Bモデルの生成は重みを`./Yume-5B-720p`に置いて`bash scripts/inference/sample_5b.sh`を実行する。Windowsでは`run_oneclick_debug.bat`を実行し、表示されたURLをブラウザーで開く手順がある。

## 変更履歴

- 2026-12-05: 初回登録
