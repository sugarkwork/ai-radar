---
name: "Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation"
genre: "article"
url: "https://program2video.github.io/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "プロジェクトページは今回の取得環境から開けず、対話エディタの挙動は独立確認できていない。論文はコードとベンチマークを採択後に公開すると記載している。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131048799803982011"]
fetched_at: "2026-12-28T00:55:35.162375+00:00"
---

# Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

## テーマ

- Program2Videoは、物体の位置・動き・タイミング・前後関係やカメラ移動などを視覚プログラムで指定し、動画生成を制御する研究手法。

## 著者の主張

- 著者らは、プログラムをコンパイルしてプレビュー可能な制御動画にし、動画モデルを呼び出す前に編集できると説明している。論文では、モーショングラフィックスのテンプレートから得た時空間情報を使って動画拡散モデルを調整し、現実映像や編集タスクでも既存の制御方法より幾何・時間精度が高かったこと、Physics-IQ Verifiedで基盤のWan 2.2から12ポイント向上したことを報告している。これらは論文中の著者らの評価結果であり、独立実測ではない。

## 裏取り・注意点

- 論文に記載された流れは、対象の状態や動き、カメラ移動などをDSLの視覚プログラムとして記述し、コンパイラが動きを計算して制御動画へ変換、その制御をプレビュー・編集してから動画モデルへ渡すもの。論文はコードとベンチマークを採択後に公開予定としている。X投稿にある具体例や対話エディタの細部は、今回取得できた一次資料からは個別に確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らの論文と公開日：[arXiv:2612.13678](https://arxiv.org/abs/2612.13678)。プロジェクトページ：[Program2Video](https://program2video.github.io/)。

## 変更履歴

- 2026-12-28: 初回登録
