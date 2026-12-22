---
name: "Krita AI Diffusion"
genre: "image-gen"
url: "https://github.com/Acly/krita-ai-diffusion"
repo: "Acly/krita-ai-diffusion"
license: "GPL-3.0"
stars: 11081
language: "Python"
created: "2023-09-01"
updated: "2026-12-21"
forks: 684
open_issues: 88
commits_30d: 77
commit_cadence: "daily"
commits_90d: 100
size_kb: 34544
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:43:35.656928+00:00"
---

# Krita AI Diffusion

## 出来ること

- Krita内で画像の生成・編集を行うプラグインです。READMEは、選択範囲を使った生成塗りつぶし・拡張・オブジェクトの追加や除去、ライブペインティング、アップスケーリング、画像編集指示による変更、ControlNet制御、領域ごとのテキスト指定、生成ジョブのキューと履歴を挙げています。利用できるモデルとしてFlux 2、Z-Image、Stable Diffusion 1.5/XL/Illustriousを記載しています。

## 目的・背景

- テキストから画像全体を生成する際の予測しにくさに対して、選択範囲、既存コンテンツの編集、領域指定、参照画像やスケッチなどで生成を制御し、Kritaの描画・編集ワークフローに統合することを目指すとREADMEにあります。

## 依存関係

- READMEではComfyUIをバックエンドとして使用すると説明しています。自動セットアップのほか、手動導入または既存サーバーへの接続も可能とされています。互換性に必要な拡張機能とモデルは公式セットアップ資料を参照するよう案内されています。

## 実行条件

- README記載の必要Kritaバージョンは6.0.1以降です。Windows、Linux、macOSに対応。ローカル実行ではNVIDIA GPUのVRAM 6GB以上を推奨し、NVIDIAはCUDA（Windows/Linux）、AMDはROCm（Windows/Linux）、IntelはXPU（Windows/Linux）、Apple SiliconはmacOS 14以降のMPSに対応すると記載されています。CPUも対応しますが非常に遅いとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) Krita 6.0.1以降を用意。2) 公式リリースからプラグインZIPをダウンロード。3) Kritaで「Tools ▸ Scripts ▸ Import Python Plugin from File...」を選び、ZIPを指定してインストール。4) Kritaを再起動し、Settings ▸ Dockers ▸ AI Image GenerationからDockerを表示。5) Docker内のConfigureでローカルサーバーのセットアップを開始するか、接続する。

## 変更履歴

- 2026-12-22: 初回登録
