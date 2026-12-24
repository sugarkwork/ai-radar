---
name: "Spleeter"
genre: "other"
url: "https://github.com/deezer/spleeter"
repo: "deezer/spleeter"
license: "MIT"
language: "Python"
flags: ["unverified"]
risk_notes: "READMEには、事前学習済みモデルのライセンス条件が明記されていません。コードのMITライセンスとモデルの利用条件は区別してください。Apple M1ではTensorFlow互換性に関する既知の問題が記載されています。"
stars: 28583
forks: 3043
open_issues: 284
size_kb: 9633
created: "2019-09-26"
updated: "2026-10-28"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2135795452389802279"]
fetched_at: "2026-12-24T18:28:35.070593+00:00"
---

# Spleeter

## 出来ること

- 音声をボーカルと伴奏の2ステム、ボーカル・ドラム・ベース・その他の4ステム、またはボーカル・ドラム・ベース・ピアノ・その他の5ステムに分離できます。CLIまたはPythonライブラリとして利用できます。

## 目的・背景

- Deezerの音源分離ライブラリです。分離済み音源のデータセットを使ったモデル学習機能と、分離用の事前学習済みモデルを提供するとREADMEに記載されています。

## 依存関係

- READMEのクイックスタートではffmpegとlibsndfileを先に導入し、その後pipでSpleeterをインストールする手順が示されています。TensorFlowを利用します。

## 実行条件

- READMEにはpipまたはDockerでの利用方法が案内されています。Apple M1ではTensorFlow互換性に関する既知の問題が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ffmpegとlibsndfileを導入し、`pip install spleeter`を実行します。入力音声を用意して、`spleeter separate -p spleeter:2stems -o output audio_example.mp3`を実行すると、READMEの例では出力フォルダーにボーカルと伴奏のWAVファイルが生成されます。

## 変更履歴

- 2026-12-24: 初回登録
