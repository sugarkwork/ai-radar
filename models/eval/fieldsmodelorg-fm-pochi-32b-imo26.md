---
name: "FM-Pochi-32B-IMO26"
genre: "eval"
url: "https://huggingface.co/fieldsmodelorg/FM-Pochi-32B-IMO26"
model: "fieldsmodelorg/FM-Pochi-32B-IMO26"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "IMO 2025の結果は資料間で不一致。モデルカードは30/42点・GPT-5.6-sol採点、作者論文は28/42点・人間の専門家による確認と記載しているため、投稿の28点をモデルカードの記述としては掲載しない。評価結果は作者側の報告であり、ここでは独立再現していない。"
downloads: 0
likes: 3
created: "2026-07-14"
updated: "2026-09-02"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/crazyMLguy/status/2131896182184272298"]
fetched_at: "2026-12-15T06:56:33Z"
---

# FM-Pochi-32B-IMO26

## 出来ること

- 数学の証明作成を目的とした32Bモデル。モデルカードは、IMO 2026の6問で21/42点、元IMO参加者による人手採点と報告している。これは作者側の評価報告で、独立実測ではない。

## 目的・背景

- AllenAI OLMo 3.1 32B Thinkを基に、attention-sink構造変更とDeepSeek tokenizerを導入し、数学証明向けに学習した研究用モデル。カードはモデルをgenerate–verify–refine方式の推論ハーネスと組み合わせて使うよう案内している。

## 収録ファイル

- BF16チェックポイントが複数のサブフォルダーに収録されている。モデルカードが推奨する `opd-32b-bf16-step-225` は、リポジトリ直下ではなくサブフォルダーをローダーに指定する。

## 実行条件

- 作者のハーネスREADMEは8基のH200またはB200 GPU、Docker、NVIDIA GPUアクセスを挙げ、重みのダウンロード用に約64 GB/チェックポイントとドラフト約5 GBを案内している。モデルはattention-sink対応パッチが必要で、通常の未パッチ実行では数値が誤るとモデルカードが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEの手順例：公式コンテナを起動し、コンテナ内で `./download_models.sh step225` を実行して重みを取得し、`./scheduler.sh config-model-step225-budget-xhigh.yaml /workspace/runs/step225-xhigh` で推論する。READMEは8×H200またはB200を前提にし、Dockerイメージと公開重みはログイン不要、Hugging Faceトークン不要と記載。これは資料記載の手順であり、ここでは実行・再現していない。

## 変更履歴

- 2026-12-15: 初回登録
