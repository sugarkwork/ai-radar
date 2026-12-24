---
name: "Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection"
genre: "article"
url: "https://arxiv.org/abs/2612.37660"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "性能と計算資源に関する数値は著者らの報告で、独立検証済みではありません。arXivページでは論文はNature Communications誌で審査中とされています。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136160338034716741"]
fetched_at: "2026-12-24T18:30:48.913334+00:00"
---

# Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection

## テーマ

- 異種のクライアントモデル間でソフトラベルを共有する連合蒸留において、共有プロキシデータのうちクライアントの分布外（OOD）サンプルを検出し、フィルタリングする方法を扱う。

## 著者の主張

- 著者らはFed-OODを提案し、分布比推定器による分布学習段階を設けず、クライアント自身の出力を再利用して事後OOD検出を行うと説明している。要旨では、ベースラインとの20設定中14設定で最高性能を得たこと、およびNVIDIA Jetson AGX Orin上のプロファイリングで密度比推定器よりフィルタリング資源消費が大幅に少なかったことを報告している。これらは論文著者による報告である。

## 裏取り・注意点

- arXivの論文ページで要旨、著者、投稿履歴を確認。具体的な数値は要旨に記載された著者報告であり、独立実測としては確認していない。ページにはNature Communications誌で審査中と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.37660

## 変更履歴

- 2026-12-24: 初回登録
