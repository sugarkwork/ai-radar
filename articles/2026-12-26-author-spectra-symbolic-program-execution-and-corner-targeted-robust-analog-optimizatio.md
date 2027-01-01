---
name: "SPECTRA: Symbolic Program Execution and Corner-Targeted Robust Analog Optimization"
genre: "article"
url: "https://arxiv.org/abs/2612.50620"
published: "2026-12-26"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138967363236122878"]
fetched_at: "2027-01-01T13:36:35.838614+00:00"
---

# SPECTRA: Symbolic Program Execution and Corner-Targeted Robust Analog Optimization

## テーマ

- SKY130プロセスのアナログ回路設計で、SPICEシミュレーション予算を抑えつつ45個のプロセス・電圧・温度（PVT）条件への適合を目指す、SPECTRAの二層最適化フレームワーク。

## 著者の主張

- 著者は、言語モデルに生のトランジスタ寸法ではなくgₘ/Iᴅ、チャネル長、枝電流などを扱う実行可能な設計プログラムを生成させ、BSIM4ルックアップテーブルから素子寸法へ変換すると説明している。内側の数値探索はその設計パラメータを調整し、外側ではSPICE診断に基づいてプログラム修正または探索範囲の調整を行う。45条件すべてを毎回評価せず、アクティブな条件集合で探索し、予測順に未評価条件をバッチ検証して違反条件を追加する方法も記載されている。

著者の実験報告では、認証済みSKY130ベンチマーク59件で全体のクロージャ率63.56%、45コーナーPVTクロージャ率51.43%としている。これらは論文中の評価結果であり、独立した再測定ではない。

## 裏取り・注意点

- arXivの論文本体にフレームワークの構成、評価条件、結果が記載されている。論文はコード・ベンチマーク・検証ハーネスの公開先として著者のGitHubリポジトリを案内している。ここでは論文記載の手法と著者報告の実験結果を確認した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（本文・公開日）：https://arxiv.org/html/2612.50620v1
arXiv書誌情報：https://arxiv.org/abs/2612.50620

## 変更履歴

- 2027-01-01: 初回登録
