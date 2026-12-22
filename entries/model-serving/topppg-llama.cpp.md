---
name: "llama.cpp（topppg fork）"
genre: "model-serving"
url: "https://github.com/topppg/llama.cpp"
repo: "topppg/llama.cpp"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-11-05"
updated: "2026-12-01"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 447675
archived: false
flags: ["unverified"]
risk_notes: "ページ単位スパースdecodeの実装・効果は添付READMEでは確認できない。投稿者の説明として扱い、このリポジトリでの実装状況は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122480816433377340"]
fetched_at: "2026-12-22T10:42:11.307500+00:00"
---

# llama.cpp（topppg fork）

## 出来ること

- READMEでは、C/C++によるLLMおよびVLM推論、量子化、複数のCPU・GPUバックエンド、CPUとGPUを併用する推論を説明している。ページ単位スパースdecodeはREADMEで確認できず、投稿者が示したブランチの機能として未確認。

## 目的・背景

- READMEは、幅広いハードウェアで最小限のセットアップと高い性能を目指し、ローカルまたはクラウドでLLM/VLM推論を可能にすることを目的としていると説明する。

## 依存関係

- READMEは「Plain C/C++ implementation without any dependencies」と記載する一方、プロジェクトがggmlライブラリ上に構築されているとも記載している。

## 実行条件

- READMEには、CPU・GPUなど複数のバックエンドと対象デバイスが記載されている。個別環境の要件はビルド文書を参照する構成だが、添付内容だけでは対象ブランチ固有の条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、インストールスクリプト、llama.app、Docker、リリース済みバイナリ、ソースビルドの選択肢を案内している。モデルの実行例は `llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF`、APIサーバーの起動例は `llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF`。これらは添付READMEの一般的な例で、対象ブランチのスパースdecode手順ではない。

## 変更履歴

- 2026-12-22: 初回登録
