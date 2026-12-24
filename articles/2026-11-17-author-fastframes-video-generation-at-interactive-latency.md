---
name: "FastFrames: Video Generation at Interactive Latency"
genre: "video-gen"
url: "https://arxiv.org/abs/2611.23226"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123083820887089217"]
fetched_at: "2026-12-24T07:12:26.176643+00:00"
---

# FastFrames: Video Generation at Interactive Latency

## テーマ

- 自己回帰型動画拡散モデルの応答遅延を短縮するFastFramesの設計と、カメラ入力などに応じる動画生成への適用。

## 著者の主張

- 著者らは、推論時のVAEデコードを低解像度ConvNeXtベースのヘッドと線形層によるアップサンプリングに置き換え、KVキャッシュ更新には軽量な学習済みネットワークを使うほか、システム最適化を適用したと説明している。論文ではFastFrames-S（1.3B）がNVIDIA B200 1基で36 ms/frame、FastFrames-L（14B）がB200 8基で45 ms/frameと報告。Appleの公式READMEには、テキストから832×480、81フレーム、16 fpsの出力例と、LingBotを使ったキーボード操作デモの起動手順がある。これらは著者・配布者による報告で、独立実測ではない。

## 裏取り・注意点

- 論文はarXivで2026-11-17提出、v2は2026-11-26改訂と確認。公式リポジトリREADMEも、モデル規模、推論手順、出力例、Linux x86-64・NVIDIA GPU・CUDA 12.8互換ドライバーという実行条件を記載している。ここに記した速度はB200上の論文・公式資料の測定条件に限られ、他のGPUや環境での速度・品質は未確認。FastFramesコードはApple Sample Code License、LingBot-World v2のコードと重みは上流のCC BY-NC-SA 4.0とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・公開日: https://arxiv.org/html/2611.23226
公式リポジトリREADME: https://github.com/apple-aiml-research/ml-fastframes
公式プロジェクトページ: https://apple-aiml-research.github.io/ml-fastframes/

## 変更履歴

- 2026-12-24: 初回登録
