---
name: "DNA Factory"
genre: "other"
url: "https://github.com/dnotitia/dna-factory"
repo: "dnotitia/dna-factory"
license: "Apache-2.0"
stars: 118
language: "Python"
created: "2026-08-31"
updated: "2026-11-19"
forks: 19
open_issues: 7
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 1607
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120427138981539959"]
fetched_at: "2026-12-02T05:24:29.281309+00:00"
---

# DNA Factory

## 出来ること

- READMEによると、Hugging Face TRLとDeepSpeedを使い、SFT、DPO、GRPO、OPD、SDFTの学習を実行できます。YAMLまたはCLIで設定し、DDPやDeepSpeed ZeRO-1/3を使った複数GPU実行例もあります。チェックポイントごとのベンチマークをInspectで行い、W&Bに記録する機能も案内されています。

## 目的・背景

- READMEでは、LLMのPost-Trainingに使う軽量で方針を絞った学習スタックとして説明されています。

## 依存関係

- READMEはHugging Face TRLとDeepSpeedを基盤として明記しています。導入手順は`uv sync`です。

## 実行条件

- READMEの例はPythonスクリプトを実行する形式で、`uv sync`後に仮想環境を有効化してSFTを起動します。複数GPUの例ではAccelerateを使用します。必要なGPUメモリや単一GPUでの実行条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`uv sync`、`source .venv/bin/activate`の後、`python sft.py`を実行します。設定を指定する場合は`python sft.py --config <設定YAML>`を使います。

## 変更履歴

- 2026-12-04: 初回登録
