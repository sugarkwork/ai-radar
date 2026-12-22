---
name: "HivisionIDPhoto"
genre: "image-gen"
url: "https://github.com/Zeyi-Lin/HivisionIDPhotos"
repo: "Zeyi-Lin/HivisionIDPhotos"
license: "Apache-2.0"
stars: 21929
language: "Python"
created: "2023-06-18"
updated: "2026-12-18"
forks: 2561
open_issues: 108
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 48890
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:45:28.399607+00:00"
---

# HivisionIDPhoto

## 出来ること

- 公式READMEでは、人物画像の切り抜き、サイズ指定による証明写真の生成、背景色の追加、六寸の写真レイアウト作成を案内している。Gradio Demoから操作する方法と、Python推論コマンドを使う方法がある。READMEは「智能换正装（waiting）」とも記載しており、利用可能な機能としては確認できない。投稿の「写真スタジオ」や、RAW現像・修復などの機能はREADMEで確認できなかった。

## 目的・背景

- READMEは、さまざまな撮影状況の画像を認識・切り抜きし、証明写真を生成するための実用的なアルゴリズム開発を目的としていると説明している。

## 依存関係

- READMEの準備手順では、Python 3.7以上（主なテスト環境はPython 3.10）と、`requirements.txt`および`requirements-app.txt`のインストールを案内している。人物切り抜きにはモデル重みファイルのダウンロードが必要。顔検出モデルの追加設定は任意として説明されている。

## 実行条件

- README記載のOSはLinux、Windows、macOS。CPUのみでの推論に対応すると説明されている。GPUを使う場合、READMEでは現行版でNVIDIA GPU加速の対象となるモデルを`birefnet-v1-lite`とし、約16GBのVRAM、CUDA、cuDNN、および対応する`onnxruntime-gpu`・`torch`の導入を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython推論例では、依存関係をインストールし、切り抜きモデルの重みを用意した後、次のコマンドで証明写真を生成する。`python inference.py -i demo/images/test0.jpg -o ./idphoto.png --height 413 --width 295`。背景切り抜きのみの場合は、例として`python inference.py -t human_matting -i demo/images/test0.jpg -o ./idphoto_matting.png --matting_model hivision_modnet`を示している。

## 変更履歴

- 2026-12-22: 初回登録
