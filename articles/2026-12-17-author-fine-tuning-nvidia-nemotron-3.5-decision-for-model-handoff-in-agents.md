---
name: "Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents"
genre: "article"
url: "https://huggingface.co/blog/nvidia/nemotron-decide-handoff"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "評価結果は記事執筆者らの報告で、独立実測ではない。ベンチマークには公開版と異なる内部Nemotron 3.5 Decision重みを基にしたLoRAアダプターを使用したと記事に記載されている。記事に示された手順の実用性・再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NVIDIAAI/status/2135047036139708569"]
fetched_at: "2026-12-21T17:39:11.273058+00:00"
---

# Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents

## テーマ

- Nemotron 3.5 Decisionをコーディングエージェントの引き継ぎ判定器としてファインチューニングし、NeMo Switchyardで高性能モデルから効率モデルへ一方向に引き継ぐ構成を解説する技術記事。

## 著者の主張

- 記事では、各ツール実行後に元タスク・会話履歴・過去のNOT_READY判定をDecisionモデルへ渡し、READYスコアが設定閾値を超えると次のリクエストから効率モデルへ切り替える構成を説明している。学習データは過去の軌跡を教師モデルが判定したラベルから作成し、LoRA rank 16、alpha 32、dropout 0、学習率1×10⁻⁵、global batch size 32で調整したと記載。Terminal-Bench 2.1では閾値0.5で、著者らの2回の実行において高性能モデル単独比のactor API支出が44.2%減、解決数平均は70/89対69/89だったと報告。DeepSWE 1.1では閾値0.9で支出39.0%減、解決率66.08%対高性能モデル単独69.03%と報告している。これらは記事の報告値である。

## 裏取り・注意点

- 記事本文で手法、学習設定、閾値、ベンチマークの比較条件と限界を確認。記事自身が、READYスコアは正解確率として較正されておらず最適閾値はワークロードとモデルの組み合わせ次第であること、教師ラベルにも誤りうることを説明している。また、ベンチマークで使ったLoRAアダプターは公開版と異なる内部ベース重みで学習したと記載。評価値の独立再現や記載手順の実用性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://huggingface.co/blog/nvidia/nemotron-decide-handoff

## 変更履歴

- 2026-12-22: 初回登録
