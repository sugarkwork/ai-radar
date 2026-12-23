---
name: "Apostate"
genre: "other"
url: "https://github.com/heterodoxin/apostate"
repo: "heterodoxin/apostate"
license: "MIT"
language: "Python"
created: "2026-05-30"
updated: "2026-12-05"
stars: 73
forks: 8
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 1170
archived: false
flags: ["unverified"]
risk_notes: "拒否率・delivery・KLなどの結果はREADMEに記載された作者側の評価値で、独立した再現確認はない。利用時に有害な依頼へ応答し得ることもREADMEが明記している。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135686107308167586"]
fetched_at: "2026-12-23T21:44:12.992514+00:00"
---

# Apostate

## 出来ること

- READMEは、instruction-tuned LLMの拒否動作を重み編集で弱め、通常のTransformersチェックポイントとして保存するツールと説明している。作者の説明では、既定のdiode方式は拒否を起こす入力に条件付きで作用し、KCRN方式も利用できる。Transformers、vLLM、llama.cpp/GGUF、Ollama、LM Studioでの利用をREADMEが挙げている。

## 目的・背景

- READMEは、通常入力への影響を抑えながら拒否を減らすことを目的として説明している。Qwen3-8Bのdelivery 90.6%、held-out KL 0.00065などの数値は作者が記載した評価結果であり、独立実測ではない。

## 依存関係

- README記載の手動インストール依存は、NVIDIA向けがPyTorch CUDA cu128版と transformers、accelerate、datasets、safetensors、bitsandbytes、textual。AMD/ROCm向けはPyTorch rocm6.4版と transformers、accelerate、datasets、safetensors、textual。TUIはTextual製の純PythonでNode依存はないとされる。

## 実行条件

- READMEはPython 3.10以上を掲げ、GPUの可視性確認と実GPUカーネル実行を含む `apostate doctor` の実行を案内している。AMD RDNA4（gfx1201）はROCm 6.4以上が必要と記載。大規模モデルの必要GPU容量などはモデルや方式に依存するため、README記載の個別評価値を一般条件として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順：`git clone https://github.com/heterodoxin/apostate.git`、`cd apostate`、`pip install -e .`、`apostate setup`。インストール後は `apostate doctor` を実行するよう案内されている。AMD環境ではsetupがROCm経路を提示し、RDNA4にはROCm 6.4以上が必要とREADMEにある。

## 変更履歴

- 2026-12-23: 初回登録
