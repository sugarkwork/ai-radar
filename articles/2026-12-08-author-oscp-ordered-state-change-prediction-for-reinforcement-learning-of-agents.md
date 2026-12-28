---
name: "OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents"
genre: "article"
url: "https://arxiv.org/abs/2612.13675"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "実験結果と推論時コストに関する記述は著者らの報告。独立した再現・実用環境での有効性は未確認。論文の対象実験はALFWorld、WebShop、ScienceWorldのテキスト環境であり、GUIや実ウェブ環境への適用結果は示されていない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130755849706741857"]
fetched_at: "2026-12-28T08:46:15.930275+00:00"
---

# OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

## テーマ

- 基盤モデルを使うエージェントの強化学習に、成功軌跡から抽出したタスク関連の状態変化を時間順に予測する補助目的を加えるOSCPを解説する論文。

## 著者の主張

- 著者らは、同一の方策モデルに状態変化の自己回帰クロスエントロピー損失を加え、RL目的と共同最適化すると説明。Qwen2.5-7B-InstructでALFWorldの平均成功率84.6%、WebShopの73.9%を報告し、ScienceWorldでは訓練成功率40%到達に必要なrolloutがGRPO比40.6%少なかったとしている。追加の環境インタラクションや独立した世界モデルは不要で、推論時コストも増えないという説明も著者らの主張。

## 裏取り・注意点

- 論文には具体的な構築・学習手順がある。各更新で方策からrolloutを収集し、成功軌跡を選び、環境が提供する構造化状態からタスク関連の変化を抽出して元の時間順に並べる。各時点の観測履歴と予測指示を入力、成功終了までの変化列を教師信号とし、共有方策にRL損失と補助クロスエントロピー損失を合わせて学習させる。本文記載の手順・実験報告は確認済みだが、独立再現や実用上の再現性は未確認。実験対象は3つのテキスト環境で、GUI・実ウェブへの適用は検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文と公開日：[arXiv:2612.13675](https://arxiv.org/abs/2612.13675)。本文：[HTML版](https://arxiv.org/html/2612.13675v2)。

## 変更履歴

- 2026-12-28: 初回登録
