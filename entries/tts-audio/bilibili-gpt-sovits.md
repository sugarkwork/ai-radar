---
name: "GPT-SoVITS"
genre: "tts-audio"
url: "https://github.com/bilibili/GPT-SoVITS"
repo: "bilibili/GPT-SoVITS"
license: "MIT"
stars: 64945
language: "Python"
created: "2024-01-14"
updated: "2026-11-11"
forks: 6890
open_issues: 924
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 14906
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/munaguovuo/status/2134464300097941853"]
fetched_at: "2026-12-21T04:10:50.714863+00:00"
---

# GPT-SoVITS

## 出来ること

- 公式READMEは、5秒の音声サンプルを使うZero-shot TTS、1分の学習データを使うFew-shot TTS、学習データと異なる言語での推論を機能として説明しています。音声伴奏分離、学習セットの自動分割、中国語ASR、テキストラベル付けのWebUIツールも記載されています。音声の類似性・自然さや推論速度に関する記載はプロジェクト側の説明・報告であり、独立した実測結果とは区別してください。

## 目的・背景

- 少量の音声サンプルや学習データを使った音声変換・音声合成を行うWebUIとしてREADMEに紹介されています。READMEでは、Few-shot TTSについて1分の学習データによる声の類似性と自然さの向上をうたっています。

## 依存関係

- 手動導入のREADME手順では、Conda環境、`extra-req.txt`と`requirements.txt`のPython依存関係、FFmpegを案内しています。Ubuntu/Debianではlibsox-dev、WindowsではVisual Studio 2017再頒布可能パッケージも案内されています。

## 実行条件

- READMEのテスト済み環境表にはPython 3.9〜3.12、複数のPyTorch/CUDA構成、Apple siliconおよびCPUの構成が記載されています。OS別の導入手順ではWindows 10以降、Linux、macOSを案内しています。macOSについては、Mac GPUで学習したモデルの品質が他デバイスで学習したものより大幅に低くなるため、当面CPUを使うとの注記があります。

対応言語: READMEはクロスリンガル推論の対応言語として英語、日本語、韓国語、広東語、中国語を列挙している。（出典: https://github.com/bilibili/GPT-SoVITS）
日本語対応: READMEによると、日本語は学習データと異なる言語でのクロスリンガル推論に対応する言語の一つ。（出典: https://github.com/bilibili/GPT-SoVITS）

## 最短手順

- READMEのLinux向け手順は、`conda create -n GPTSoVits python=3.10`、`conda activate GPTSoVits`の後、`bash install.sh --device <CU126|CU128|ROCM|CPU> --source <HF|HF-Mirror|ModelScope> [--download-uvr5]`を実行するものです。WindowsではPython 3.10のConda環境を作成・有効化してから、`pwsh -F install.ps1 --Device <CU126|CU128|CPU> --Source <HF|HF-Mirror|ModelScope> [--DownloadUVR5]`を実行する手順が記載されています。

## 変更履歴

- 2026-12-21: 初回登録
