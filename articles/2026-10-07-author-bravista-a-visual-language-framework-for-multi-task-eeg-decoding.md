---
name: "BraVista: A Visual Language Framework for Multi-Task EEG Decoding"
genre: "article"
url: "https://arxiv.org/abs/2610.09355"
published: "2026-10-07"
flags: ["unverified"]
risk_notes: "性能や有効性に関する記述は論文著者らの実験報告であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arnaudmercier/status/2136829463677612253"]
fetched_at: "2026-12-26T15:06:15.416678+00:00"
---

# BraVista: A Visual Language Framework for Multi-Task EEG Decoding

## テーマ

- EEG信号を時間周波数画像に変換し、タスク別の自然言語指示と組み合わせて、視覚言語モデルによる複数タスクのデコードを行う研究。

## 著者の主張

- 著者らは、チャネルごとの短時間フーリエ変換（STFT）スペクトログラムを格子状に配置し、Qwen3-VL-2Bを継続事後学習してEEGデコードに適応させる手法を提示している。視覚エンコーダを微調整し、言語モデル側にはLoRAを用いる。4つのEEGデータセットで評価し、低データ条件でマルチタスク学習が性能を改善したことなどを報告している。これらは論文中の著者らの実験結果。

## 裏取り・注意点

- arXivの論文本文で手法、構成、評価対象を確認。本文には実装・ハイパーパラメータ設定の付録もある。公開ページの記載では2026-10-07に初回投稿、2026-12-24に改訂版v2。独立した再現確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v2）: https://arxiv.org/html/2610.09355v2

## 変更履歴

- 2026-12-26: 初回登録
