---
name: "Tess-4.5-26B-A3B"
genre: "coding-agent"
url: "https://huggingface.co/migtissera/Tess-4.5-26B-A3B"
model: "migtissera/Tess-4.5-26B-A3B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "掲載された性能値や必要VRAM・メモリ量は作者のモデルカードに記載された報告で、こちらで独立再現していない。"
downloads: 1749
likes: 111
created: "2026-11-27"
updated: "2026-11-27"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/migtissera/status/2126349424406503712"]
fetched_at: "2026-12-15T08:28:43.439689+00:00"
---

# Tess-4.5-26B-A3B

## 出来ること

- ソフトウェア開発とエージェント型コーディング向けに調整されたInkling 2 Miniベースのモデル。モデルカードでは、ツール定義を渡すとツール呼び出しを行い、定義がなければテキストで応答すると説明されている。作者の評価報告はSWE-Bench Pro v2 Hardで82.4%（42/51）、LongBench v2の1Mコンテキスト設定で67.2%（338/503）。比較対象の基盤モデル値はそれぞれ77.9%、66.9%で、作者によればSWE-Benchは51課題規模のため課題単位の変動に注意が必要。モデルカードは英語でのソフトウェア開発・エージェント用途を主眼とし、一般会話・創作・画像理解は調整の対象外としている。

## 目的・背景

- 作者Migel TisseraによるInkling 2 Miniのファインチューン。モデルカードによると、匿名化した実際のエージェント型コーディングセッション等を使い、attention projectionとunembedding headにLoRAを適用し、専門家層とloop controllerは固定して学習した。学習はThinking MachinesのTinker上で行われたと記載されている。

## 収録ファイル

- 公式リポジトリにはREADME、チャットテンプレート、設定・トークナイザー類、重みファイルmodel-00001-of-00001.safetensors、補助重みmtp.safetensors等がある。READMEでは本体を約20.2 GBのNVFP4/MXFP8・BF16混合チェックポイントとして案内。GGUF版は別リポジトリで、llama.cpp用のNVFP4 GGUF、vision mmproj、DSpark draftを含む構成として紹介されている。

## 実行条件

- モデルカード記載の条件: vLLMまたはSGLangでは単一の24–32 GB以上のGPUを案内し、vLLMは0.35.0以上またはnightlyを指定。GGUFとllama.cppではApple Siliconのユニファイドメモリ32 GB以上、または24 GB RTX 4090を案内している。カード記載のコンテキスト上限は1,048,576トークン。これらのハードウェア要件と速度・メモリ見積もりは作者の説明であり、実機で独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードは、システムプロンプトに作業ディレクトリを明示し、実際に使うツール定義を渡す手順を示す。vLLMの例は `vllm serve migtissera/Tess-4.5-26B-A3B --tensor-parallel-size 1 --reasoning-parser inkling --enable-auto-tool-choice --tool-call-parser inkling --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'`。推論時は `reasoning_effort` に `xhigh`（低遅延優先なら `high`）を指定する例がある。モデルカード記載のコマンドと設定であり、ここでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
