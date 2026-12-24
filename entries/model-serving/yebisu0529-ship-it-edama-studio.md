---
name: "Edama Studio"
genre: "model-serving"
url: "https://github.com/yebisu0529-ship-it/edama-studio"
flags: ["unverified"]
risk_notes: "README記載の性能値・VRAM使用量・出力一致は作者による報告で、独立した実機検証は未確認です。リポジトリのライセンスは取得済み情報で不明です。 GitHub APIでライセンスを確認できていません。"
repo: "yebisu0529-ship-it/edama-studio"
stars: 12
forks: 1
open_issues: 0
size_kb: 6795
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/studio_yebisu/status/2135915449498137010"]
fetched_at: "2026-12-24T17:32:17.467844+00:00"
---

# Edama Studio

## 出来ること

- READMEでは、対象の31.2Bモデル向けに、外付け条件付きメモリとLooped LoRAを扱う省VRAMハイブリッド推論エンジン、OpenAI互換HTTP/SSEサーバー、日本語小説執筆・キャラクターロールプレイ用Webスタジオを提供すると説明しています。小説スタジオは構成案を編集してから本文を生成する手順、縦書き・横書き切替、Markdown/TXT保存に対応すると記載されています。キャラクタースタジオは指定形式のデータ取り込み、品質検査、Looped LoRA学習起動、LoRA/Engram切替を備えるとされています。これらの機能説明はREADME上の記載です。

## 目的・背景

- READMEによると、llama.cppやvLLMでは動かないとするEdamaEngramSidecarと、厳密3値化モデル向けのLooped LoRAを単一GPUの6〜8 GiB級VRAMで動かす目的で設計されています。作者はCPU上のネイティブSIMDカーネルでMoE層を計算し、GPU側のVRAM使用を抑える構成を説明しています。

## 依存関係

- READMEの導入手順ではPython環境にパッケージをeditable installします。Ubuntu/WSL2/ColabではC++17カーネル等のためbuild-essentialとpython3-devを先に導入する手順、WindowsではCUDA版PyTorchを指定する手順が記載されています。任意のネイティブCPU-MoEバックエンドとしてRustまたはMinGW-w64 g++が案内されています。追加依存や全依存関係の確定情報は、このREADME本文だけでは確認できません。

## 実行条件

- READMEはUbuntu、WSL2、Google Colab、Windowsを導入先として記載し、GPU利用時は単一GPUを使うと説明しています。CPU専用起動も案内されています。対象モデルはREADME掲載のStudioYebisu-ship-it各モデルで、モデル形式によって内蔵エンジン対応と外部llama.cpp向けが分かれています。必要VRAMや速度はハードウェアとモデル形式に依存し、README記載のベンチマークは特定のBlackwell GPUとRyzen 9 7950X3D環境での作者報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ubuntu/WSL2/Colabでは、READMEの手順に従いビルドツールを導入し、リポジトリをcloneして `pip install -e .` を実行します。WindowsではCUDA版PyTorchを指定してインストールする手順が記載されています。導入後は例として `edama-studio --preload rp-ternary --vram-budget-gib 7.3 --open-browser` で起動します。READMEは起動後のURLを非公開情報として省略しているため、ここでは補いません。

## 変更履歴

- 2026-12-24: 初回登録
