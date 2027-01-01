---
name: "PerturbOracle: Knowledge-Guided Contrast Transfer for Fast and Auditable Prediction of Unseen Perturbations"
genre: "article"
url: "https://arxiv.org/abs/2611.37414"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "性能値やベースラインとの比較は論文著者による報告であり、独立した再現・実測は確認していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138968126486134896"]
fetched_at: "2027-01-01T13:35:21.503788+00:00"
---

# PerturbOracle: Knowledge-Guided Contrast Transfer for Fast and Auditable Prediction of Unseen Perturbations

## テーマ

- 遺伝子発現に対する未観測の摂動の影響を予測する方法。

## 著者の主張

- 著者らは、学習時の遺伝子平均を基準に、生物学的知識カーネルを介して符号付き・大きさ付きの応答コントラストを転送し、差次的発現（DE）と変化方向（DIR）の判定に用いるPerturbOracleを提案している。論文では、言語モデルやGPUを使わず標準CPUで数分以内に学習・推論できると説明し、4つのPerturbQA細胞株などでベースラインを上回ったと報告している。また、線形なコントラスト転送により予測を知識源や学習摂動ごとの寄与に分解できるとしている。

## 裏取り・注意点

- 手法の説明と評価値はarXiv掲載論文に記載された著者の報告。独立した再現や実機での動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文（本文・要旨・投稿履歴）。

## 変更履歴

- 2027-01-01: 初回登録
