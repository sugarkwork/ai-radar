---
name: "Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement"
genre: "article"
url: "https://arxiv.org/abs/2611.29513"
published: "2026-11-22"
flags: ["unverified"]
risk_notes: "著者が報告する結果はQwen3.8-27Bを用いたDAPO-Mathの実験に基づく。別モデル・タスクへの一般化や再現性は、この資料だけでは確認できない。arXivの投稿論文であり、査読済みとは確認できない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/kalyan_kpl/status/2125460362426560530"]
fetched_at: "2026-12-04T11:31:15.403433+00:00"
---

# Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement

## テーマ

- SELFWRITEは、言語モデルが自身の重みと活性を調べ、勾配降下を使わずに低ランクの重み編集プログラムを作成する、反復型の自己編集手法。

## 著者の主張

- 著者らは、Qwen3.8-27BとDAPO-Mathを用いた5世代の実験で、ゲート精度が73.95%から76.45%へ上がり、ループが参照しない保留テスト分割でもavg@4が76.30%から77.75%、pass@4が82.60%から84.80%になったと報告している。候補編集を現行モデルと隠れたゲートセットで比較し、厳密に改善した編集を統合する手順も説明されている。これらは論文著者の報告であり、独立した実測としては扱っていない。

## 裏取り・注意点

- arXivの概要で手法と数値を確認した。報告された実験は特定のモデルと数学タスクに限られており、他のモデルや領域での有効性、長期反復時の安定性はこの資料からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://arxiv.org/abs/2611.29513

## 変更履歴

- 2026-12-04: 初回登録
