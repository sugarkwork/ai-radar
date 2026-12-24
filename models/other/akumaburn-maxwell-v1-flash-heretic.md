---
name: "Maxwell-V1.0-Flash — Heretic Abliterated (BF16)"
genre: "other"
url: "https://huggingface.co/akumaburn/Maxwell-V1-Flash-heretic"
model: "akumaburn/Maxwell-V1-Flash-heretic"
license: "apache-2.0"
downloads: 131
likes: 1
created: "2026-11-17"
updated: "2026-11-17"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードは安全調整を意図的に除去し、危険・違法・非倫理的な依頼にも応答しうると明記。配布者が示す100件の有害指示テスト結果も、作者による測定値であり独立検証ではない。 配布者の評価値はモデルカードに記載された作者自身の測定で、独立検証ではない。元モデルのタスクベンチマークはこの派生版で再実行されておらず、その性能が保たれるとは確認されていない。配布者は有害な依頼にも応答しうると述べ、無断で人に届く環境への配備を避けるよう記載している。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123024814134743515"]
fetched_at: "2026-12-24T04:23:54.425695+00:00"
---

# Maxwell-V1.0-Flash — Heretic Abliterated (BF16)

## 出来ること

- 配布者の説明では、Maxwell-V1-Flashを基に拒否方向をdirectional ablationで除去したBF16の派生モデル。35B総パラメータ、3BアクティブのMoE構成を引き継ぐ。作者は安全調整を除いた結果、元モデルが拒否する危険・違法・非倫理的な依頼にも応答しうるとしている。

## 目的・背景

- 配布者は研究用成果物と位置付け、解釈可能性・安全性研究、レッドチーミング、評価用途を挙げている。元モデルのタスクベンチマークはこの派生版では再実行されていない。

## 収録ファイル

- 配布者の説明では、BF16重みは69GB、34,270テンソルで元モデルと同じシャード構成。変更箇所はレイヤー8〜44のself_attn.o_projとexpert w2。その他のファイル、トークナイザー、チャットテンプレート、generation config、LICENSEは元モデルと同一とされる。

## 実行条件

- 配布者は元モデルと同じベンダー提供vLLMイメージを案内し、BF16重み69GBは64GB GPU 1枚に収まらないと記載。提示例ではtensor-parallel-sizeを2に設定。具体的な動作条件はGPU構成に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では `hf download akumaburn/Maxwell-V1-Flash-heretic --local-dir "$PWD/Maxwell-V1-Flash-heretic"` で取得し、`maxwellmodel/vllm-openai:v0.30.0` を使ってvLLMサーバーを起動する。例には `--trust-remote-code`、`--block-size 128`、`--tensor-parallel-size 2`、`--reasoning-parser qwen3`、`--enable-auto-tool-choice`、`--tool-call-parser qwen3_coder` が含まれる。配布者は元モデル推奨のtemperature=0.6、top_p=0.95、top_k=20も案内している。

## 変更履歴

- 2026-12-24: 初回登録
