---
name: "Deep-Live-Cam"
genre: "video-gen"
url: "https://github.com/hacksider/Deep-Live-Cam"
repo: "hacksider/Deep-Live-Cam"
license: "AGPL-3.0"
stars: 98785
language: "Python"
created: "2023-09-24"
updated: "2026-11-08"
forks: 14433
open_issues: 56
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 26
size_kb: 156324
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2124494392677278043"]
fetched_at: "2026-11-23T12:14:21.046417+00:00"
---

# Deep-Live-Cam

> 出典の確認日時: 2026-11-23 12:13 UTC ～ 2026-11-23 12:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、1枚の画像からリアルタイムの顔交換と動画ディープフェイクを行うソフトウェアと説明されている。口元を元の映像に保つMouth Mask、複数対象への顔割り当て、ライブ配信などの機能も記載されている。これらはREADME上の説明であり、独立した実機検証ではない。

## 目的・背景

- READMEは、AI生成メディアの制作、カスタムキャラクターのアニメーション、コンテンツ制作などを用途として挙げる。実在人物の顔を使う場合は同意を得て、共有時にディープフェイクであることを明示するよう求めている。

## 依存関係

- 手動導入ではPython 3.11〜3.14（3.14推奨）、pip、git、ffmpeg、WindowsではVisual Studio 2022 Runtimeが記載されている。モデルとしてgfpgan-1024.onnxとinswapper_128_fp16.onnxをmodelsフォルダーへ配置する。GPU実行には追加設定があり、NVIDIAではCUDA Toolkit 12.8.0、cuDNN 8.9.7 for CUDA 12.xとonnxruntime-gpu 1.26.0、Apple SiliconではCoreML実行プロバイダーを使う手順が示されている。

## 実行条件

- READMEはWindows、Linux、macOSの手動導入手順を掲載し、GPUがない場合はpython run.pyでCPU実行できると説明している。初回実行時に約300MBのモデルをダウンロードすると記載。NVIDIA GPUでは--execution-provider cuda、Apple SiliconではPython 3.14環境で--execution-provider coremlを指定する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順は、リポジトリをcloneし、指定された2つのONNXモデルをmodelsフォルダーに置き、仮想環境を作成してrequirements.txtから依存関係を導入する流れ。GPUなしならpython run.pyで起動する。READMEは技術スキルが必要で初心者向けではないとし、簡易導入版も案内している。

## 変更履歴

- 2026-12-05: 初回登録
