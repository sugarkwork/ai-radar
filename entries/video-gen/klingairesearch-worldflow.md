---
name: "WorldFlow"
genre: "video-gen"
url: "https://github.com/KlingAIResearch/WorldFlow"
repo: "KlingAIResearch/WorldFlow"
license: "Apache-2.0"
stars: 37
language: "Python"
created: "2026-12-20"
updated: "2026-12-23"
forks: 0
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 13466
archived: false
flags: ["unverified"]
risk_notes: "READMEによると実行にはBF16対応CUDA GPUが必要で、テキスト動画生成ではWorldFlow重みに加えてLTX-2.3とGemma 3 12Bのモデルファイルが必要です。Gemmaの利用にはモデルページでのライセンス同意と、読み取り権限付きHugging Faceトークンでのログインが必要と記載されています。モデルのライセンス条件や実際の実行結果はこのREADMEだけでは確認していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2135784247613108698"]
fetched_at: "2026-12-24T03:49:28.376676+00:00"
---

# WorldFlow

## 出来ること

- READMEはWorldFlowを、シーンで「何が起きるか」を描画前にモデル化し、その後に見た目を生成するテキスト動画生成システムと説明しています。Stage 1のState GeneratorがテキストからV-JEPA 2.1表現のトークン列を生成し、Stage 2のVisual Rendererが状態と同じプロンプトを使って動画を描画します。投稿者は、動きを保ったまま新しいプロンプトで見た目を変えられると述べています。外観編集の節もREADMEにありますが、添付本文では節の詳細を確認できません。

## 目的・背景

- READMEの説明では、構造・動きと色・質感・照明を別段階で扱い、状態表現を先に生成してから動画フレームへ描画します。状態生成にはV-JEPA 2.1の表現空間でのRiemannian flow matching、描画にはVAE潜在空間でのEuclidean flow matchingを用いると記載されています。

## 依存関係

- READMEのテキスト動画生成手順にはWorldFlowのState GeneratorとRGB Renderer、LTX-2.3 dev、Gemma 3 12Bが必要と記載されています。ファインチューニング用データ準備ではV-JEPA 2.1 ViT-G encoderも案内されています。

## 実行条件

- README記載の条件はLinux、Python 3.11または3.12、Git、BF16対応CUDA GPUです。Gemma 3 12Bの取得にはモデルページでのライセンス同意と、読み取り権限付きHugging Faceトークンでのログインが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、リポジトリルートで仮想環境を作成して有効化し、`python -m pip install -e .`を実行します。指定された4つのモデル項目を`checkpoints/`へ配置し、英語の詳細プロンプトを`worldflow-generate --prompt "..." --seed 42 --output outputs/video`へ渡すと、`rgb.mp4`と`state.safetensors`を保存する手順が示されています。READMEは短いプロンプトを詳細化するテンプレートも案内しています。

## 変更履歴

- 2026-12-24: 初回登録
