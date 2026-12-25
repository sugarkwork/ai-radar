---
name: "Aurora2-400M-A20M"
genre: "other"
url: "https://huggingface.co/AuroraAI-Research/Aurora2-400M-A20M"
license: "apache-2.0"
model: "AuroraAI-Research/Aurora2-400M-A20M"
downloads: 1319
likes: 48
created: "2026-11-18"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2123369711438278789"]
fetched_at: "2026-12-25T01:40:52Z"
---

# Aurora2-400M-A20M

## 出来ること

- 因果的な文章生成を行うベース言語モデル。作者によると総約4億パラメータのうち、トークンごとに約1,905万が有効となる。指示追従向けの教師あり調整やRLHFは未実施。作者は100Bトークンで事前学習し、HellaSwagの正規化精度38.36%、PIQAの正規化精度66.92%を報告している。評価値は作者の報告。

## 目的・背景

- 小規模言語モデル、疎なMoEのルーティング、最適化、学習効率の研究や追加学習の起点を想定。各層に32個のルーティング対象エキスパートと1個の共有エキスパートを持つ。

## 収録ファイル

- モデルカードはルートにFP32、bf16/にBF16、fp16/にFP16の重みを収録すると説明。トークナイザーはルートに配置。重み形式はSafetensors。

## 実行条件

- Transformersのカスタムコードを使用するため、モデルカードの例ではtrust_remote_code=Trueを指定。実装はCUDA上でBF16の活性化を使用し、BF16対応CUDA GPUを推奨。コンテキスト長は2,048トークン。バッチサイズ1またはパディングなしのバッチを推奨し、ビームサーチは非対応。

対応言語: 英語中心の文章生成。その他の言語の対応範囲は不明。（出典: https://huggingface.co/AuroraAI-Research/Aurora2-400M-A20M）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersのpipelineでtext-generationを指定し、モデルIDにAuroraAI-Research/Aurora2-400M-A20Mを渡す。モデルカードの例ではtrust_remote_code=Trueを使用する。生成はBOSまたはEOSで停止すると説明されている。

## 変更履歴

- 2026-12-25: 初回登録
