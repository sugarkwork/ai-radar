---
name: "Voicebox"
genre: "tts-audio"
url: "https://github.com/jamiepine/voicebox"
repo: "jamiepine/voicebox"
license: "MIT"
stars: 63379
language: "Python"
created: "2026-01-25"
updated: "2026-12-16"
forks: 8064
open_issues: 528
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 107511
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Venomz0_/status/2134398782070510019"]
fetched_at: "2026-12-21T16:53:39.580243+00:00"
---

# Voicebox

## 出来ること

- 公式READMEはVoiceboxをローカルで動作するAI音声スタジオと説明し、音声クローン、複数エンジンによる音声合成、音声入力、読み上げ用APIおよびMCPサーバーを挙げています。READMEの記載であり、各機能の実機動作を独立検証したものではありません。

## 目的・背景

- READMEでは、音声生成と音声入力を一つのアプリで扱うローカルファーストのツールとして紹介されています。プライバシーや代替製品との比較はREADME上の説明です。

## 依存関係

- READMEにある実行形態は macOS（MLX/Metal）、Windows（CUDA）、Linux（CUDAまたはROCm）、Dockerです。Intel ArcはPyTorchのXPUビルドを使ったソース実行に限ると記載されています。

## 実行条件

- READMEはmacOS、Windows、Linux向けインストーラーとDockerの配布を案内しています。Linux AppImageはglibc 2.35以上、debはDebianおよびUbuntu向けと記載されています。

対応言語: READMEは音声生成を23言語で提供するとしています。対応言語一覧や各エンジンごとの条件は、このREADME抜粋では確認できません。（出典: https://github.com/jamiepine/voicebox）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownload欄から利用OS向けの配布物を選びます。Linux AppImageは実行権限を付けて起動し、debは `sudo apt install ./Voicebox_<version>_amd64.deb` でインストールする手順が記載されています。Dockerは `docker compose up` と案内されています。

## 変更履歴

- 2026-12-22: 初回登録
