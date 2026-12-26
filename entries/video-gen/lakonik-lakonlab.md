---
name: "LakonLab / pi-H3"
genre: "video-gen"
url: "https://github.com/Lakonik/LakonLab"
repo: "Lakonik/LakonLab"
flags: ["unverified"]
risk_notes: "投稿にあるB200で768p動画がリアルタイムより高速、RTX 3090でComfyUIを使い768p動画が40秒未満という性能値は、添付READMEでは確認できない。READMEの一般的なpi-H3紹介と投稿者の性能主張を区別している。"
stars: 647
forks: 41
open_issues: 16
size_kb: 21512
language: "Python"
created: "2025-10-16"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/HanshengCh/status/2124140029715087809"]
fetched_at: "2026-12-26T14:12:13.951319+00:00"
---

# LakonLab / pi-H3

## 出来ること

- READMEはLakonLabを大規模拡散モデルの実験用コードベースとし、pi-H3を「Video Generation in 2–4 Steps Without a VAE Decoder」として掲載している。

## 目的・背景

- LakonLabのREADMEには、pi-H3の公式コードベースであること、2026年のブログ記事としての掲載、ComfyUI拡張とデモへのリンクが記載されている。

## 依存関係

- README記載の導入前提はLinux（Ubuntu 20以上でテスト）とPyTorch 2.9以上（主に2.10、2.11でテスト）、setuptools。CUDA拡張のビルドにはPyTorchと対象GPUに対応するCUDA toolkitのnvccとC++コンパイラが必要。CUDA拡張は任意で、初回使用時にコンパイルされる。

## 実行条件

- READMEの例ではPython 3.10のuv環境を作り、PyTorchを導入した後、リポジトリ直下で `uv pip install -e . --no-build-isolation` を実行する。システムCUDAとPyTorchビルドのCUDAが異なる場合、LD_LIBRARY_PATHが原因でcuBLASエラーになることがあるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿ってLinux上にPython 3.10のuv環境を作成し、setuptoolsと利用環境に合うPyTorchを導入してから、リポジトリ直下で `uv pip install -e . --no-build-isolation` を実行する。READMEはCUDA 12.8向けPyTorch 2.10.0の例も示す。

## 変更履歴

- 2026-12-26: 初回登録
