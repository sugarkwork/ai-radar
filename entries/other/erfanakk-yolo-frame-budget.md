---
name: "yolo-frame-budget"
genre: "other"
url: "https://github.com/erfanakk/yolo-frame-budget"
repo: "erfanakk/yolo-frame-budget"
license: "AGPL-3.0"
stars: 9
language: "Python"
created: "2026-12-25"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 25172
archived: false
flags: ["unverified"]
risk_notes: "READMEのFPS値は作者による記載で、記載されたWindows 11・Python 3.12・RTX 5060 Ti・YOLO26s・2本の動画での測定結果です。README自身が、2動画・1 GPU・1モデルサイズに限られること、1080pの検出一致は精度評価ではないこと、torch.cuda._compile_kernelがprivate APIで変更され得ることを明記しています。他環境での再現性は未確認です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/tokufxug/status/2137720823914135586"]
fetched_at: "2026-12-29T04:27:48.919326+00:00"
---

# yolo-frame-budget

## 出来ること

- 動画入力のYOLO推論パイプラインを、GPU動画デコード（NVDEC）、前処理をまとめたCUDAカーネル、FP16、CUDA graph、channels_lastを使って段階的に実装・計測する例を提供。README記載の作者測定では、RTX 5060 Ti上で1080p動画が81 FPSから505 FPS、4K動画が39 FPSから483 FPSになっています。

## 目的・背景

- 動画推論の時間を段階ごとに測り、各変更の影響を比較するためのPython/PyTorch実装。READMEでは、推論結果の枠がホストメモリに届くまでを計測対象とし、簡易パイプラインとの検出一致も掲載しています。検出一致は正解ラベルに対する精度評価ではないと説明されています。

## 依存関係

- READMEにはrequirements.txtからのインストール手順があります。依存パッケージの個別名やバージョンはREADME本文に記載されていません。

## 実行条件

- NVIDIAのハードウェア動画デコーダーを備えたGPUが必要。READMEに記載されたテスト環境はWindows 11、Python 3.12です。CUDA graphは固定入力サイズを必要とし、torch.cuda._compile_kernelはprivate PyTorch関数で変更される可能性があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載の動画2本とYOLO26s重みをdata/に用意して、`pip install -r requirements.txt`を実行。その後、`python test_pipeline.py`でカーネルとgraphのチェックを行い、`python bench.py pipeline`でパイプラインを計測します。これはREADME掲載の手順であり、ここでは実行していません。

## 変更履歴

- 2026-12-29: 初回登録
