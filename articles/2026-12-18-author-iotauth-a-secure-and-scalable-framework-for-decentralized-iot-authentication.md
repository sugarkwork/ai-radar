---
name: "IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication"
genre: "article"
url: "https://arxiv.org/abs/2612.31308"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "評価値は著者の報告であり、独立実測ではない。要旨に記載された評価はCMU Keystroke Dynamics Benchmark Datasetの10人分、リクエスト提出のHyperledger Caliper測定、2仮想CPUでの暗号化評価に限られる。一般環境での実用性や再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135051380582723935"]
fetched_at: "2026-12-21T17:38:13.029563+00:00"
---

# IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication

## テーマ

- IoTシステム向けのブロックチェーン対応・連合型分散認証フレームワークを提案する論文。

## 著者の主張

- 著者は、CKKS準同型暗号による暗号文上の行動特徴評価、VRFと実績に基づく二段階の検証者選出、BLS集約署名、W3C DID/VCを組み合わせる方式を説明している。要旨では、CMU Keystroke Dynamics Benchmark Datasetの10人分で連合学習精度91.94%（集中学習91.84%）、検証EER 11.2%、sidechainあたり毎秒36.2～42.5件のリクエスト提出、2仮想CPUで1リクエストあたり暗号化評価1.97秒と報告している。これらは論文著者による評価結果。

## 裏取り・注意点

- arXivの論文ページで題名、著者、要旨、提出履歴を確認。公開ページの要旨にある評価条件は限定的で、独立した再現や実運用での性能・安全性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.31308

## 変更履歴

- 2026-12-22: 初回登録
