---
name: "Whisper-CD: Accurate Long-Form Speech Recognition using Multi-Negative Contrastive Decoding"
genre: "article"
url: "https://arxiv.org/abs/2603.06193"
published: "2026-03-06"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138454895074115820"]
fetched_at: "2026-12-31T05:12:09.015775+00:00"
---

# Whisper-CD: Accurate Long-Form Speech Recognition using Multi-Negative Contrastive Decoding

## テーマ

- Whisperなどの大規模 encoder-decoder 音声認識モデルで長時間音声を処理する際の幻覚、反復、内容の欠落に対し、学習を追加せず推論時のデコーディングを変更する Whisper-CD を提案する研究論文。

## 著者の主張

- 著者らは、通常音声のロジットと、ガウスノイズ付加・無音信号・時間方向のシフトを加えた音声から得る負例ロジットを対比し、log-sum-exp で統合してトークン単位にデコードする手法を説明している。論文の要旨では、英語の長時間音声ベンチマーク5種で評価し、CORAAL の WER を最大24.3ポイント低減、ビームサーチに対してトークン生成スループットを48%向上させたと著者らが報告している。また、再学習せず既存の Whisper システムに適用できると述べている。これらは論文中の著者による評価・適用性の主張である。

## 裏取り・注意点

- arXiv の論文ページで題名、著者、公開日、要旨、掲載先を確認。評価対象は要旨に記載された英語の長時間音声ベンチマーク5種であり、結果を他言語・他条件へ一般化できるかはこの記載だけでは確認できない。独立した再現実験や実運用での効果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ: https://arxiv.org/abs/2603.06193

## 変更履歴

- 2026-12-31: 初回登録
