---
name: "e-means: outperforming k-means (in one-tenth the epochs)"
genre: "article"
url: "https://arxiv.org/html/2611.09501v1"
published: "2026-11-06"
flags: ["unverified"]
risk_notes: "性能値は論文著者らの実験報告であり、独立検証ではない。比較は論文記載のデータセット、設定、評価条件に基づく。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/tokufxug/status/2120703916606415024"]
fetched_at: "2026-12-05T02:14:37.301781+00:00"
---

# e-means: outperforming k-means (in one-tenth the epochs)

## テーマ

- 大規模なベクトル埋め込みのクラスタリングに向けて、ミニバッチk-meansの重心更新を改良する手法。

## 著者の主張

- 著者らは、ミニバッチごとの割当点数とベクトル和を指数移動平均で更新し、コサインスケジュールによる減衰、空クラスタの再初期化、初期化・最終化戦略を組み合わせると説明している。複数の埋め込みデータセットで、Lloyd法の25エポック時の損失を1.4〜2.6エポックで下回り、GPU実行時間で9.5〜45.5倍の高速化を得たと報告。10 billion件のDINO埋め込みを約1,670万クラスタに分ける実験も記載されている。これらは著者らの評価結果。

## 裏取り・注意点

- 論文では通常の割当は全重心との距離を計算し、クラスタ数が非常に多い場合はIVFによる近似割当を検討している。実験では複数の埋め込みデータセットと特定のCPU/GPU環境を使用。したがって速度や損失の主張は対象データ・設定に依存する。論文ページから公式実装としてFaissのcontrib/e_meansが案内されている。指定された公式GitHub READMEは閲覧ツールで取得できず、README記載事項との照合は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（arXiv HTML）: https://arxiv.org/html/2611.09501v1
公式実装リンク（論文内）: https://github.com/facebookresearch/faiss/tree/main/contrib/e_means

## 変更履歴

- 2026-12-05: 初回登録
