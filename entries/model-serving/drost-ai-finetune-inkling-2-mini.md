---
name: "finetune-inkling-2-mini"
genre: "model-serving"
url: "https://github.com/drost-ai/finetune-inkling-2-mini"
repo: "drost-ai/finetune-inkling-2-mini"
license: "MIT"
stars: 22
language: "Python"
created: "2026-11-30"
updated: "2026-11-30"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 65
archived: false
flags: ["unverified"]
risk_notes: "性能・速度・コストの数値はREADME記載の作者報告であり、独立検証は未確認。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/migtissera/status/2127486213879947518"]
fetched_at: "2026-12-01T03:36:37.626067+00:00"
---

# finetune-inkling-2-mini

## 出来ること

- Inkling-2-Mini向けLoRA SFTのデータ作成・検証・学習、会話データの自己蒸留、アダプターのロスレスマージ、GGUF出力、Tinker・llama.cpp・vLLM・SGLangでの利用手順を提供する。READMEは作者のベンチマーク結果として、Tess-4.5-26B-A3BのSWE-Bench Pro v2 Hard 82.4%などを掲載している。

## 目的・背景

- READMEによると、Inkling-2-MiniではTokenizerの誤フォールバック、LoRA構成切替、長いコンテキスト、量子化出力、24 GB GPUでのメモリ不足などに注意が必要で、それらへの設定や回避手順をまとめている。

## 依存関係

- README記載のrequirementsはPythonパッケージの最低バージョンとしてtinker>=0.40.1、tinker-cookbook>=0.7.1、tml-renderers>=0.5.0を指定。llama.cppでのGGUF変換・ローカル配信や、vLLM・SGLangでのセルフホストも手順に含む。

## 実行条件

- READMEのオフラインクイックスタートはPython 3.12とuvを使用し、合成データ生成、データ準備、学習スモークテスト、マージのセルフテストを実行する。Tinkerで学習・推論する手順もあり、Tinker呼び出しはtrain.pyに--trainを指定する場合と説明されている。ローカル配信にはMacまたは単一GPU環境向けの手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのオフライン手順は、uvでPython 3.12の仮想環境を作り、requirements.txtを導入後、scripts/make_synthetic_rows.py、scripts/prepare_dataset.py、scripts/train.py、scripts/merge_lossless.py selftestを順に実行する。

## 変更履歴

- 2026-12-04: 初回登録
