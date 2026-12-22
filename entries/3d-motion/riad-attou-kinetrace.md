---
name: "KineTrace"
genre: "3d-motion"
url: "https://github.com/Riad-Attou/kinetrace"
repo: "Riad-Attou/kinetrace"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-08-06"
updated: "2026-09-19"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8461
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、KineTrace自体がテスト済みなのは64-bit Arch Linux。WindowsとApple Silicon macOSは期待互換の手順で、テスト済みリリース対象ではない。GEM-XはLinuxのみ。単眼3Dの深度、接触、遮蔽関節は推定値で近似となる場合がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135133218458468485"]
fetched_at: "2026-12-22T01:18:13.082852+00:00"
---

# KineTrace

## 出来ること

- 1人が映った動画から同期した2Dランドマークと3Dポーズデータを生成し、診断用3Dスケルトンや再構成表示を共通タイムラインで確認できる。MediaPipeまたは任意のNVIDIA GEM-Xバックエンドを選択でき、JSON、実験的BVH、GEM-XのSOMAモーションを出力する。READMEでは、深度・接触・遮蔽された関節は単眼映像からの推定のため近似となり得ると説明している。

## 目的・背景

- ローカルで動画を扱うモーションキャプチャスタジオとして説明されている。動画、抽出ランドマーク、出力データは利用者のコンピューターに留まる設計。

## 依存関係

- MediaPipeモードの前提はPython 3.12推奨、Python仮想環境、Node.js 22以降、npm、FFmpeg。Linux/macOSの手順ではMakeも必要。GEM-Xには対応するNVIDIA GPUとドライバー、Git、Git LFS、uvが追加で必要。

## 実行条件

- MediaPipeはCPUで動作し、Linux、Windows、Apple Silicon macOS向け。ただしREADMEでKineTrace自体のテスト済み環境としているのは64-bit Arch Linuxで、Windows/macOSは期待互換の未テスト経路。Intel Macは固定されたMediaPipeリリースで非対応。GEM-XはLinuxのみで、CUDA対応NVIDIA GPUが必要、VRAM 8 GB推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxまたはApple Silicon macOSでは、前提ツールをPATHに用意して `make bootstrap`、続けて `make dev` を実行する。Windows PowerShellでは `py -3.12 -m venv .venv`、`.\.venv\Scripts\python.exe -m pip install --upgrade pip`、`.\.venv\Scripts\python.exe -m pip install -e './backend[dev]'`、`npm --prefix frontend install`、`.\.venv\Scripts\python.exe scripts\download_models.py` を実行し、別々のPowerShellウィンドウでREADME記載のuvicorn起動コマンドと `npm --prefix frontend run dev` を実行する。GEM-XはLinuxで前提ツールを導入後、`git lfs install`、`make gemx`、`make dev`。READMEはGEM-X用チェックポイントのダウンロードに数GB必要と記載している。

## 変更履歴

- 2026-12-22: 初回登録
