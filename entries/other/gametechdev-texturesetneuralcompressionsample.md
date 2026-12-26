---
name: "Intel Texture Set Neural Compression Sample"
genre: "other"
url: "https://github.com/GameTechDev/TextureSetNeuralCompressionSample"
repo: "GameTechDev/TextureSetNeuralCompressionSample"
license: "unknown"
stars: 131
language: "C++"
created: "2025-05-27"
updated: "2026-11-23"
forks: 29
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 27784
archived: true
flags: ["unverified"]
risk_notes: "リポジトリはアーカイブ済みで、Intelは保守・修正・更新を保証せず、パッチも受け付けないとREADMEに記載。投稿の「192 MBから10.63 MBへ94%削減」およびNVIDIA RTX 4000/5000・AMD Radeon RX 9000での検証は、添付READMEでは確認できない。READMEの実行前提はDirectX 12 Cooperative Vectors対応GPU（例: Intel Lunar Lake以降またはArc Bシリーズ以降）、対応ドライバー、Windows Developer Mode、C++20、Visual Studio 2022以降、CMake 3.8以降、DirectX 12 Agility SDK 717とDirectX Compiler 8.2502.8以降。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Pirat_Nation/status/2132340808355566030"]
fetched_at: "2026-12-26T18:58:29.530813+00:00"
---

# Intel Texture Set Neural Compression Sample

## 出来ること

- DirectX 12 Cooperative Vectorsを利用するテクスチャセット・ニューラル圧縮のサンプルアプリケーション。READMEには圧縮率や画質・VRAM使用量の比較結果は記載されていない。

## 目的・背景

- Cooperative Vectorsを使い、ハードウェアアクセラレーションされた行列積ユニットへベンダー横断でアクセスする機能を示すデモ。GDC 2025のAdvanced Graphics Summitで発表されたとREADMEに記載。

## 依存関係

- DirectX 12 Cooperative Vectors対応GPUと対応ドライバー、Windows Developer Mode、C++20対応コンパイラー、Visual Studio 2022以降、CMake 3.8以降が必要。DirectX 12 Agility SDK 717（previewまたはそれ以降）とDirectX Compiler 8.2502.8以降も必要で、dependencies.batによる取得方法が案内されている。

## 実行条件

- READMEが例示するGPUはIntel Graphics Lunar Lake以降、またはIntel Arc Bシリーズ以降。ビルド後の実行ファイルはdino_danger.exe。READMEはDirectX 12 Cooperative Vectors対応を前提としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、DirectX 12 Agility SDK 717とDirectX Compiler 8.2502.8以降を用意する。buildディレクトリで `cmake .. -DDX12_SDK_VERSION=717`、続けて `cmake --build . --config Release` を実行。`output/bin/Release` から `dino_danger.exe --data-dir ../../..` で起動する。README記載の手順であり、実行結果は独立検証していない。

## 変更履歴

- 2026-12-26: 初回登録
