---
name: "Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone"
genre: "article"
url: "https://arxiv.org/abs/2612.43997"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "性能向上は論文内の実験報告であり、独立した再現・実用環境での検証は確認していません。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138092774704431333"]
fetched_at: "2026-12-31T21:33:01.813534+00:00"
---

# Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone

## テーマ

- ラベル付き質問・回答データを用意せず、生の複数セッション対話から長期記憶エージェントを強化学習する手法「Memory Self-Play（MemSP）」を提案する論文。

## 著者の主張

- 論文によると、単一の言語モデルが記憶を管理するwriter、対話から質問を作るproposer、記憶だけを使って回答するsolverの3役を担い、各役割を強化学習で共同訓練する。著者らは複数のモデル規模・系列で記憶性能が向上し、訓練に使っていないベンチマークにも転移したと報告している。

## 裏取り・注意点

- 論文本文には、訓練時は生の対話のみを使い、評価には保留された対話に関する人手注釈付き質問を使う設定と、各役割が相互に学習信号を与える手順が記載されている。性能結果は著者らの実験報告であり、独立再現や実運用での有効性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（論文本文・要旨・投稿日）。

## 変更履歴

- 2026-12-31: 初回登録
