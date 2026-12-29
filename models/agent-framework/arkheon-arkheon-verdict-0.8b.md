---
name: "Arkheon-Verdict-0.8B"
genre: "agent-framework"
url: "https://huggingface.co/Arkheon/Arkheon-Verdict-0.8B"
model: "Arkheon/Arkheon-Verdict-0.8B"
license: "apache-2.0"
downloads: 543
likes: 11
created: "2026-12-07"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "正答率・レイテンシは配布者が記載した評価結果で、独立実測ではない。評価は英語・トルコ語の11クラス技術運用分類に特化した条件であり、他のタスクへの一般化や日本語対応は確認できない。"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2130365543399997534"]
fetched_at: "2026-12-29T01:04:46Z"
---

# Arkheon-Verdict-0.8B

## 出来ること

- 配布元の説明では、ユーザー依頼を技術運用タスクの複数ルートへ振り分ける分類モデル。選択肢ごとの判定スロットを一度の非因果 forward pass で採点し、文章生成を行わずにルートを選ぶ設計。

## 目的・背景

- 配布者は、エージェントのルーティングに汎用LLMで文章を生成する代わりに、判定に特化した小型モデルを使うことで処理時間を抑える狙いを説明している。比較結果は配布者による報告で、評価条件に依存する。

## 収録ファイル

- モデルカードにはBF16のmodel.safetensors、Q6_K GGUF、LoRA adapter、WHITEPAPER.md、assets/、推論・学習・GGUF書き出し用scripts/の記載がある。ライセンスはApache-2.0とされる。

## 実行条件

- 配布者のベンチマークはRTX 4080 Laptop（12 GB VRAM）で単体実行したと記載。Q6_K GGUFは630 MB。実行方法や必要ソフトウェアの詳細はモデルカードと付属スクリプトを参照。評価で示された速度が異なる環境でも得られるかは未確認。

対応言語: モデルカードは英語・トルコ語のバイリンガル技術運用分類として説明。（出典: https://huggingface.co/Arkheon/Arkheon-Verdict-0.8B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにある推論・学習スクリプトおよびllama.cpp向けの例を参照して利用する。モデルカードは対象を英語・トルコ語の11クラス技術運用分類に特化したチェックポイントと説明している。

## 変更履歴

- 2026-12-29: 初回登録
