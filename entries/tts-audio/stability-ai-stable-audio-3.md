---
name: "Stable Audio 3"
genre: "tts-audio"
url: "https://github.com/Stability-AI/stable-audio-3"
repo: "Stability-AI/stable-audio-3"
license: "MIT"
stars: 970
language: "Python"
created: "2026-03-19"
updated: "2026-11-25"
forks: 126
open_issues: 36
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 50
size_kb: 32155
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SenorEmperor/status/2130825951386931595"]
fetched_at: "2026-12-28T07:06:54.959962+00:00"
---

# Stable Audio 3

## 出来ること

- Stable Audio 3の推論とLoRA微調整を扱うリポジトリ。READMEではテキストからの音声生成、既存音声の編集、音声の一部の再生成・続きを生成する方法を掲載。モデル表ではSmall系をCPU、MediumをCUDA GPU向けとして案内し、LargeはAPI専用でこのリポジトリでは非対応としている。

## 目的・背景

- READMEによると、Stable Audio 3は推論と微調整に焦点を当てたプラットフォームで、stable-audio-toolsで得た知見をもとに構築されている。基礎研究や以前のStable Audioモデルを扱う場合はstable-audio-toolsを参照するよう案内している。

## 依存関係

- READMEの導入手順はuvを使用。CUDA版の例ではPyTorchとtorchaudio 2.7.1を指定している。MediumにはFlash Attention 2が必要と記載。

## 実行条件

- READMEのモデル表ではSmall-MusicとSmall-SFXはCPU、MediumはCUDA GPU、LargeはAPI専用。Gradio UIの起動例は `uv run python run_gradio.py --model medium`。READMEは既定のuv syncがCUDA 12.6向けPyTorchを導入すると説明し、別CUDA版を使う例も示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、必要な構成を `uv sync`（Gradio UIも使う場合は `uv sync --extra ui`）で導入し、MediumのUIは `uv run python run_gradio.py --model medium` で起動する。Mediumに必要なFlash Attention 2は環境に合うwheelを選ぶかソースから導入する。READMEではflash-attnがpyproject.tomlに宣言されていないため、残す場合は `uv sync --inexact` を使うよう案内している。

## 変更履歴

- 2026-12-28: 初回登録
