---
name: "Memorilla"
genre: "rag"
url: "https://github.com/snap-stanford/memorilla"
repo: "snap-stanford/memorilla"
license: "Apache-2.0"
stars: 1707
language: "Python"
created: "2026-06-23"
updated: "2026-12-05"
forks: 124
open_issues: 5
commits_30d: 22
commit_cadence: "daily"
commits_90d: 41
size_kb: 3132
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・精度値はリポジトリ作者の報告で、独立実測ではない。実機での再現性は未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120731824179605742"]
fetched_at: "2026-12-05T11:23:22.213858+00:00"
---

# Memorilla

## 出来ること

- 公式READMEによると、Memorillaは文書コレクション全体から質問に応じた固定数のメモリトークンを作り、凍結されたLLMへ渡すメモリシステム。README記載の例では、PersonaMem-v2の107件の過去会話を16トークンにしてQwen3-8Bで質問に回答する。

## 目的・背景

- READMEでは、LLMのコンテキスト長の制約に対し、全資料ではなく質問に必要な情報を含むメモリトークンを渡す方式として紹介されている。精度や速度の記載は作者による報告であり、独立実測ではない。

## 依存関係

- 公式READMEのインストール手順はuv、Python 3.11、CUDA対応のLinux環境を前提とする。学習ではFlashAttention-2を既定で使用し、PyTorch SDPAへの切替手順も記載。任意追加機能としてWeights & Biases、PersonalizationV4用OpenAI client、TextWorldが挙げられている。

## 実行条件

- READMEはLinuxとCUDA GPUを必要条件として挙げ、レシピはNVIDIA H100 80GB GPUで実行したと記載。Getting started例では80GB GPUが必要で、初回にモデル約25GBとテストデータ37MBをダウンロードすると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例は、`uv venv --python 3.11`で仮想環境を作成し、`uv pip install -e .`と`uv pip install --no-build-isolation flash-attn==2.7.4.post1`を実行する。次にREADME例のPythonコードで`MemoryVLLM.from_pretrained("memorilla/Memorilla-Qwen3-8B", "pmv2")`を呼び出し、`model.answer(question, documents, system_prompt=PERSONA_PROMPT)`で回答を得る。

## 変更履歴

- 2026-12-05: 初回登録
