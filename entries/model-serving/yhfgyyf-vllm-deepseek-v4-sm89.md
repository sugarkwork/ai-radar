---
name: "vllm-deepseek-v4-sm89"
genre: "model-serving"
url: "https://github.com/yhfgyyf/vllm-deepseek-v4-sm89"
repo: "yhfgyyf/vllm-deepseek-v4-sm89"
license: "Apache-2.0"
stars: 216
language: "Python"
created: "2026-06-16"
updated: "2026-12-22"
forks: 33
open_issues: 48
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 268037
archived: false
flags: ["unverified"]
risk_notes: "READMEでは8×RTX 4090の記載は歴史的な対応表・過去の起動例にあり、現行vision12の4090でのモデル全体検証は明記されていない。README中の性能・動作検証は作者の報告であり、独立確認ではない。対象GPU・モデル・リリース版ごとの実用性と再現性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125199044230209834"]
fetched_at: "2026-12-28T02:49:51.738180+00:00"
---

# vllm-deepseek-v4-sm89

## 出来ること

- READMEによると、このvLLM forkはSM89/AdaおよびSM120/RTX Blackwell上でDeepSeek-V4.1-Flash、DeepSeek-V4-Flash、DeepSeek-V4-Flash-Vision-Exp、GLM-5.3-Flashを実行するための適応を含む。READMEにはwheel導入、ソース構築、Docker利用、モデル別のvLLM起動例が掲載されている。

## 目的・背景

- 上流のvllm-project/vllmを基に、対象GPUアーキテクチャとモデル向けの変更をまとめたリポジトリ。READMEは現行vision12と、旧版のvision11などで依存バージョンや検証範囲が異なると説明している。

## 依存関係

- READMEのvision12導入例ではPython 3.12、PyTorch 2.14.0+cu130、Triton 3.8.0、Transformers 5.22.2、FlashInfer 0.7.3系を記載。wheel利用時はvLLMと対応するFlashInfer wheelを同じReleaseから導入する手順が示されている。版の組み合わせを変えた場合の互換性はREADMEの記載範囲外。

## 実行条件

- READMEの現行vision12検証環境はLinux x86_64、Python 3.12、CUDA 13系。SM89では8×L20でDeepSeek-V4.1-Flashのモデル全体検証、SM120ではRTX PRO 6000 Blackwellで算子とwheelの検証を作者が記載。8×RTX 4090の記載は歴史的な対応表・過去の例にあり、現行vision12での同GPU構成のモデル全体検証は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「2.1 预编译 wheel」に従い、新しいPython 3.12仮想環境を作成し、記載されたvision12 vLLM wheel、対応するFlashInfer vision3 wheel、Transformers 5.22.2、Triton 3.8.0を導入する。その後、対象モデルに合わせてREADMEの起動例を使う。wheel導入にはREADME記載のRelease URLへのアクセスが必要。

## 変更履歴

- 2026-12-28: 初回登録
