---
name: "SHARP QNN"
genre: "3d-motion"
url: "https://github.com/kjckangshifu/ML-Sharp-QNN"
repo: "kjckangshifu/ML-Sharp-QNN"
license: "GPL-3.0"
stars: 42
language: "C++"
created: "2026-08-15"
updated: "2026-09-25"
forks: 7
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2471
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132815441722487152"]
fetched_at: "2026-12-26T09:53:34.045998+00:00"
---

# SHARP QNN

## 出来ること

- READMEによると、Androidアプリで写真1枚から3D Gaussian Splatを生成し、PLYファイルに出力します。推論はSnapdragon端末上のQualcomm QNN HTP（Hexagon Tensor Processor）で実行する構成です。READMEはオフライン動作、EXIFからの焦点距離取得、EXIFがない場合のAnyCalibによる焦点距離推定機能も説明しています。これらはリポジトリ作者の説明で、独立した実機検証結果ではありません。

## 目的・背景

- Apple SHARPの単一画像3D Gaussian Splattingを、Snapdragon搭載Android端末向けに移植するプロジェクトです。READMEには、画像前処理、パッチ分割・統合、深度推定、Gaussian生成、PLY出力までの構成が示されています。

## 依存関係

- README記載のビルド環境はJDK 17、Android SDK Platform 35、Build Tools 35.0.0、NDK 29.0.14206865、CMake 3.22.1以上、Qualcomm QNN SDK 2.48.0です。モデル変換にはPython 3.9以上、PyTorch、onnx、onnx-simplifier、QNN SDK内のqairt-converterとqairt-quantizerが必要とされています。

## 実行条件

- README記載の対象はAndroid 12以上（API 31以上）、ARM64-v8a、Hexagon DSP搭載のSnapdragon端末で、Snapdragon 8 Gen 2以降を前提としています。READMEにはHTP v79（Snapdragon 8 Elite）でのテスト記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのビルド手順は、リポジトリをcloneし、プロジェクト直下のlocal.propertiesにAndroid SDK・NDK・QNN SDKのパスを設定、`./gradlew copyQnnLibs`と`./gradlew copyQnnSkel`を実行し、`./gradlew assembleRelease`でビルドする流れです。モデル変換は`python build_rest_pipeline.py -t dlc`が全体処理の例として記載されています。変換には元のSHARPコードベースへのアクセス、キャリブレーション画像、QNN SDKが必要です。

## 変更履歴

- 2026-12-26: 初回登録
