---
name: "GPT-SoVITS"
genre: "tts-audio"
url: "https://github.com/RVC-Boss/GPT-SoVITS"
repo: "RVC-Boss/GPT-SoVITS"
license: "MIT"
stars: 346
language: "unknown"
created: "2026-11-23"
updated: "2026-11-11"
forks: 37
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 14906
archived: false
flags: ["unverified"]
risk_notes: "5秒での類似度や約1分の学習による改善はREADMEが説明する機能で、ここでは独立実測していない。投稿にある「日本語・中国語・英語・韓国語・広東語」以外の対応条件や、音声品質・VRAM要件の詳細はこの資料だけでは確定できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/JMkernt/status/2132701069838852160"]
fetched_at: "2026-12-26T10:48:50.444293+00:00"
---

# GPT-SoVITS

## 出来ること

- 公式READMEは、5秒の音声サンプルを使うzero-shot TTS、約1分の学習データを使うfew-shot TTS、学習データとGPT/SoVITSモデル作成を支援するWebUIツールを説明している。WebUIツールとして、伴奏分離、自動音声分割、中国語ASR、テキストラベル付けを挙げている。類似度やリアリズムの向上はREADMEに記載された機能説明であり、独立実測ではない。

## 目的・背景

- 音声変換とテキスト読み上げのWebUIとして公開されている。READMEは、別言語で学習した音声からの推論を含むcross-lingual supportを説明している。

## 依存関係

- 手動導入手順では、Conda環境、Python、requirements.txtとextra-req.txtの導入、FFmpegを案内している。OS別の追加条件として、Ubuntu/Debianではlibsox-dev、Windowsではffmpeg.exe・ffprobe.exeとVisual Studio 2017の再頒布可能パッケージを記載。

## 実行条件

- READMEのtested environments表にはPython 3.9〜3.12、複数のPyTorch/CUDA構成、Apple silicon、CPUの組み合わせが記載されている。WindowsはWindows 10以降でテスト済みと記載。READMEはmacOSでGPU学習したモデルの品質が他デバイスより大幅に低くなるとして、当面CPUを使う旨も説明している。

対応言語: 音声推論は英語、日本語、韓国語、広東語、中国語に対応するとREADMEに記載。cross-lingual inferenceの説明がある。（出典: https://github.com/RVC-Boss/GPT-SoVITS）
日本語対応: 音声推論の対応言語として日本語をREADMEが明記。（出典: https://github.com/RVC-Boss/GPT-SoVITS）

## 最短手順

- WindowsではREADMEが案内する統合パッケージを取得し、go-webui.batをダブルクリックして起動する手順がある。手動導入ではCondaでPython 3.10環境を作り、OS別のinstall.ps1またはinstall.shを実行する。導入・実行は行っていない。

## 変更履歴

- 2026-12-26: 初回登録
