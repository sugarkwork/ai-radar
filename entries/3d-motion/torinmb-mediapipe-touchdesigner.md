---
name: "MediaPipe TouchDesigner Plugin"
genre: "3d-motion"
url: "https://github.com/torinmb/mediapipe-touchdesigner"
repo: "torinmb/mediapipe-touchdesigner"
license: "MIT"
stars: 2922
language: "Python"
created: "2023-08-02"
updated: "2026-11-06"
forks: 137
open_issues: 60
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 16
size_kb: 23391
archived: false
flags: ["unverified"]
risk_notes: "READMEで対応OSはMacとPCとされていますが、PCがWindowsを指すかなど詳細なOS・TouchDesigner・Chromiumのバージョン条件は確認できません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120127582322770128"]
fetched_at: "2026-11-28T18:33:05.753114+00:00"
---

# MediaPipe TouchDesigner Plugin

## 出来ること

- TouchDesigner内でMediaPipeのビジョンタスクを動かし、顔検出・顔ランドマーク、手のランドマークとジェスチャー、物体検出、ポーズランドマーク、画像セグメンテーション、画像分類の結果をDAT出力や映像・オーバーレイ付きTOP出力として扱えます。READMEによるとInteractive SegmentationとImage Embedding以外のMediaPipe vision modelsをサポートします。

## 目的・背景

- TouchDesignerからMediaPipeのビジョン機能を利用するための、GPU加速・自己完結型プラグインとして説明されています。

## 依存関係

- READMEではMediaPipeコンポーネントがChromiumブラウザーを起動してビジョンタスクを実行すると説明されています。TouchDesignerのプロジェクトファイル（.toe）とコンポーネント（.tox）を使います。

## 実行条件

- README記載ではMacとPCで動作し、インストール不要です。入力解像度は現在720pまでとされています。コンポーネントを新規プロジェクトへドラッグする際は「Enable External .tox」を選ぶよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesからrelease.zipを取得し、展開してMediaPipe TouchDesigner.toeを開きます。MediaPipe.toxを読み込み、ドロップダウンからWebカメラを選択して、使うMediaPipeモデルやオーバーレイを設定します。

## 変更履歴

- 2026-12-04: 初回登録
