---
name: "EgoCaptioner"
genre: "other"
url: "https://github.com/cactusqq/EgoCaptioner"
repo: "cactusqq/EgoCaptioner"
license: "Apache-2.0"
stars: 17
language: "Python"
created: "2026-11-18"
updated: "2026-11-20"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 14181
archived: false
flags: ["unverified"]
risk_notes: "READMEはキャプション出力の対応言語を明記していません。event_stepsのevent入力は短い英語の説明として指定されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124072830606189056"]
fetched_at: "2026-12-26T10:59:46.867129+00:00"
---

# EgoCaptioner

## 出来ること

- 一人称動画について、動画全体の概要とタイムスタンプ付きの手順を生成します。手順では、物体操作、移動、社会的なやり取り、視覚的注意を扱うとREADMEに記載されています。概要のみ、動画全体のキャプション、指定イベントに絞った手順の各タスクを選べます。

## 目的・背景

- READMEは、動画レベルの概要で場面と撮影者の活動を示し、タイムスタンプ付きの手順で活動の展開を記述する設計だと説明しています。Qwen3.5-9Bを基盤に、粗から細へのキャプション教師信号と、事実性・時間整合性・文体を対象とする強化学習で訓練したとの説明があります。これはREADME上の作者側の説明です。

## 依存関係

- READMEのセットアップでは、Conda環境定義、requirements-kernels.txt、CUDA 12.8 toolkitのnvcc、C++コンパイラを使います。バッチ推論では追加でrequirements-batch.txtからvLLMをインストールします。

## 実行条件

- Linux x86-64、BF16対応のNVIDIA Ampere・Ada・Hopper GPU、およびCUDA 12.8と互換性のあるドライバが必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`conda env create -f environment.yml`、`conda activate egocaptioner`、`python -m pip install --no-build-isolation --no-deps -r requirements-kernels.txt`を実行します。単一動画の例は`python infer.py --model Vickyinmyheart824/EgoCaptioner --video video.mp4 --task full --output outputs/full.txt`です。概要は`--task overview`、イベント指定は`--task event_steps --event "I wash the cup"`を使います。TorchCodecがFFmpeg共有ライブラリを見つけられない場合は、README記載の回避策として同じシェルで`export LD_LIBRARY_PATH="$CONDA_PREFIX/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"`を設定します。

## 変更履歴

- 2026-12-26: 初回登録
