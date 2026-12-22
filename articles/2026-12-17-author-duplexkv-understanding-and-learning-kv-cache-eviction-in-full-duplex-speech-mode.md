---
name: "DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models"
genre: "tts-audio"
url: "https://arxiv.org/abs/2612.29415"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2134120078044209487"]
fetched_at: "2026-12-22T14:44:26.032767+00:00"
---

# DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

## テーマ

- 同時に聞き取りと発話を行う音声モデルでは、無音中も音声フレームがKVキャッシュに追加される。DuplexKVは、限られたキャッシュ容量で保持する状態を学習する手法を提案する。

## 著者の主張

- 著者はL0-Gateをバックボーンと共同学習し、推論時に注意量・新しさと組み合わせて保持対象を選ぶ。JETでは生成応答に対するLLMの評価でゲートを調整する。MiniCPM-o 4.5とRaon-SpeechChatの割り込み評価で、比較対象の既存方策より高い判定スコアを得たと報告している。

## 裏取り・注意点

- 論文本文で手法と評価対象を確認。結果は著者による実験報告であり、独立再現・実用性は未確認（unverified）。割り込み評価の結果を一般的な音声品質の改善へ拡張して解釈しない。対象は論文であり、公式実装は補助資料。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Choiほか、2026年12月17日。論文 https://arxiv.org/abs/2612.29415 本文 https://arxiv.org/html/2612.29415 公式実装 https://github.com/jungwon-choi/DuplexKV

## 変更履歴

- 2026-12-22: 初回登録
