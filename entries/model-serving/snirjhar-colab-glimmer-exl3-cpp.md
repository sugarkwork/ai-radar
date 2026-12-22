---
name: "glimmer-exl3-cpp"
genre: "model-serving"
url: "https://github.com/snirjhar-colab/glimmer-exl3-cpp"
repo: "snirjhar-colab/glimmer-exl3-cpp"
stars: 5
forks: 2
open_issues: 0
size_kb: 85
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "AGPL-3.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135216340482818348"]
fetched_at: "2026-12-22T13:00:29.887010+00:00"
---

# glimmer-exl3-cpp

## 出来ること

- Muse Glimmer 1.5 30BのEXL3重みを使ったローカルCUDA推論を提供する。DFlash2、時間順序を扱う動画入力、OpenAI互換クライアント向けのチャット接続を備えるとREADMEは説明している。動画の音声は無視され、サンプリングは最大120フレーム。

## 目的・背景

- HTTPブリッジや条件を満たす推論ループをC++とCUDAで処理し、モデルやサンプリングなどにはExLlamaV3、PyTorch、TabbyAPIを使用する。srcはBlackwell M16 GEMM、CUDA QKVポインタテーブル、ネイティブC++ターゲットループに対応。releaseはEXL3 1.7.5の公式wheelを使用する。両方式でDFlash2検証と時間順序を扱う動画処理を利用できる条件が示されている。

## 依存関係

- CPythonを埋め込む構成。ExLlamaV3、PyTorch、TabbyAPIを使用する。srcは固定リビジョンのExLlamaV3を取得する。モデル重みと第三者のバイナリは別途配布される。

## 実行条件

- Windows x64またはLinux x86-64でソースからビルドする。RTX 50シリーズのSM120ではsrcと既定のnativeエンジンを推奨。READMEの機能表は単一の可視SM120 GPU、互換DFlash2アシスタント、vision有効を前提とする。12 GiBは開発目標。16 GiBプロファイルは既定でコンテキスト262144、compactは32768。各プロファイルはRAMに4 GiBのプロンプトキャッシュと1 GiBのメディアキャッシュを予約する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのdocs/build.mdに従ってビルドし、対応EXL3ターゲットとDFlash2アシスタントを用意する。RTX 50シリーズでは --backend src、他のGPUや短いビルドを選ぶ場合は --backend release を指定する。ビルド後、Windowsでは `.\glimmer-exl3-cpp.exe -m .\models\openuncensored --draft-model .\drafts\assistant --profile compact`、Linuxでは `./glimmer-exl3-cpp -m ./models/openuncensored --draft-model ./drafts/assistant --profile compact` で起動する。パスは配置先に合わせる。`--check` はモデルをロードせずメタデータとビルドファイルを確認する。

## 変更履歴

- 2026-12-22: 初回登録
