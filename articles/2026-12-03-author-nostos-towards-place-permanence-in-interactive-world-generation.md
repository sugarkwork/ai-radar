---
name: "Nostos: Towards Place Permanence in Interactive World Generation"
genre: "article"
url: "https://arxiv.org/abs/2612.04759"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "数値は論文に記載されたベンチマーク結果であり、独立した再現確認ではない。公式GitHub READMEは論文版とWindows 11量子化アプリでモデル重み・履歴キャッシュ・深度モデルが異なり、アプリの結果で論文結果を再現・判断しないよう記載している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131495507637764328"]
fetched_at: "2026-12-27T15:53:26.389261+00:00"
---

# Nostos: Towards Place Permanence in Interactive World Generation

## テーマ

- 対話型動画生成で、カメラが離れて戻ったときに背景の場所が変わってしまう問題に対し、過去視点を現在のカメラ視点へ整列して再利用する「Nostos」を提案する論文。

## 著者の主張

- 論文の要旨では、各動画区間で3D視錐台の重なりを使って過去視点を選び、画素空間で現在のカメラへワープして再エンコードすると説明している。動く人物や車両を過去の位置へ引き戻さないよう、静的表面の事前分布とNull-slotted cross-attentionを用いる。著者報告の再訪背景PSNRは、ゲームループでHy-Nomasの10.78 dBから16.46 dB、CARLAで8.55 dBから14.46 dBへ上昇し、一人称の保留評価では9.72 dBから13.67 dBへ上昇した。

## 裏取り・注意点

- arXivの論文ページで著者、公開日、要旨、および記載された評価値を確認。これらは論文中の定量評価として紹介しており、独立実測とは区別する。公式GitHub READMEではWindows 11アプリは量子化版で、論文版より画質と場所の記憶が劣り、論文結果の再現・評価には使わないよう説明されている。READMEはさらに、アプリがWindows 11とNVIDIA GPUを必要とし、リアルタイム動作ではないと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日・要旨: https://arxiv.org/abs/2612.04759
公式README（論文との差異とアプリ条件）: https://github.com/BinCVER/nostos
公式Windows 11 v1.0リリース: https://github.com/BinCVER/nostos/releases/tag/v1.0-win11

## 変更履歴

- 2026-12-27: 初回登録
