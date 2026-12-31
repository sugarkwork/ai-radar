---
name: "Scaling Attention via Feature Sparsity"
genre: "article"
url: "https://arxiv.org/abs/2603.22300"
published: "2026-03-17"
flags: ["unverified"]
risk_notes: "速度向上やベンチマーク結果は論文著者らの報告であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138461664542343677"]
fetched_at: "2026-12-31T05:03:51.900079+00:00"
---

# Scaling Attention via Feature Sparsity

## テーマ

- 系列長方向の削減とは別の軸として、クエリとキーを疎な特徴コードで表す Sparse Feature Attention（SFA）を提案し、疎な重なりを直接処理する FlashSFA カーネルを説明する論文。

## 著者の主張

- 著者らは、注意計算量を Θ(n²d) から Θ(n²k²/d) に減らせると説明。GPT-2 と Qwen3 の事前学習では密なベースラインと同等の品質を保ち、最大2.5倍の速度向上、FLOPsとKVキャッシュの約50%削減を報告している。

## 裏取り・注意点

- arXiv掲載の論文要旨と提出履歴で手法、著者らの報告、初回提出日を確認。数値は論文内の実験結果に関する著者らの主張であり、独立実測や第三者による再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2603.22300

## 変更履歴

- 2026-12-31: 初回登録
