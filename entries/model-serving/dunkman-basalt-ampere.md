---
name: "Basalt-Ampere"
genre: "model-serving"
url: "https://github.com/dunkman/Basalt-Ampere"
flags: ["unverified"]
risk_notes: "性能値はREADMEの作者報告であり、独立検証は未実施。Quick startの配布リンクはBasalt-Adaのリリースを指すため、Ampere向け配布物としての適合性は不明。"
repo: "dunkman/Basalt-Ampere"
stars: 192
forks: 25
open_issues: 9
size_kb: 63825
language: "C++"
created: "2026-12-09"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135332779457974395"]
fetched_at: "2026-12-22T12:53:41.146491+00:00"
---

# Basalt-Ampere

## 出来ること

- NVIDIA Ampere（sm_86）またはAda（sm_89）でLLMをローカル推論するエンジン。VRAMに収まらないMoEのexpertをRAMに配置でき、OpenAI・Anthropic APIを提供するとREADMEは説明する。

## 目的・背景

- Basalt-Adaを基にしたAmpere向けフォーク。sm_86向けCUDAカーネルとフォールバックを提供する。

## 依存関係

- NVIDIA R580以降のドライバー、CUDA 13のcuBLAS。ビルドにはCMake 3.30以降とNinja、LinuxではGCC 13以降、WindowsではVisual Studio 2022以降のC++ワークロードが必要。

## 実行条件

- Linux x86-64（AVX2）またはWindows 10 1903以降のx64。VRAMに収まらないexpert用のRAMが必要。Linux配布アーカイブはglibc 2.38とGLIBCXX_3.4.32を要求すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリを取得し、`cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=86 -DBASALT_MODELS=all`、`cmake --build build`を実行する。生成されたbasaltのdoctorで環境を確認する。対応モデルパックを配置し、READMEの設定例に従って`basalt serve --config basalt_config.json`で起動する。

## 変更履歴

- 2026-12-22: 初回登録
