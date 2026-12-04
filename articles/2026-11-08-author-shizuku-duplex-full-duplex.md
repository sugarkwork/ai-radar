---
name: "Shizuku-Duplex：自然な間合いで話す日本語 Full-Duplex モデル"
genre: "article"
url: "https://shizuku.ai/blog/1/"
published: "2026-11-08"
flags: ["unverified"]
risk_notes: "ベンチマーク結果は記事内の著者報告で、独立した再現確認はしていない。記事ではモデルの配布方法や利用条件を確認できない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/2020_hira/status/2119398802918609242"]
fetched_at: "2026-12-04T10:35:24.904783+00:00"
---

# Shizuku-Duplex：自然な間合いで話す日本語 Full-Duplex モデル

## テーマ

- Shizuku AIによる、日本語のFull-Duplex音声対話モデル「Shizuku-Duplex」の技術紹介。ユーザーの発話を聞きながら話す、相づちを打つ、割り込みに応じるといった会話の間合いを扱う設計を説明している。

## 著者の主張

- 著者は、80 msを1 tickとする推論、TensorRTやTritonカーネルによる最適化、interaction modelと非同期background modelの連携を説明している。また、約5分ごとに会話を要約するauto-compactionを導入したとしている。記事掲載の日本語評価では、Full-Duplexモデル中の対話自然さが最良で、応答品質はGPT-Liveに次ぐと報告している。これらは記事の著者による説明・評価結果であり、独立実測としては確認していない。

## 裏取り・注意点

- 記事本文で、モデル構成、利用例、評価指標と数値、評価上の制約が説明されている。著者は、日本語ベンチマークのデータが公開されていないこと、評価したモデルはすべてではないこと、Shizuku-DuplexとGPT-Liveの測定値に通信往復時間が含まれないことを注記している。モデルの入手・利用方法や利用条件は記事から確認できない。

対応言語: 日本語の音声対話。記事は他言語への対応拡充を今後の課題としているが、現時点の他言語対応は確認できない。（出典: https://shizuku.ai/blog/1/）
日本語対応: 日本語のFull-Duplex音声対話に対応すると記事で説明。（出典: https://shizuku.ai/blog/1/）

## 出典

- Shizuku AI「Shizuku-Duplex：自然な間合いで話す日本語 Full-Duplex モデル」https://shizuku.ai/blog/1/ （本文および公開日を確認）。

## 変更履歴

- 2026-12-04: 初回登録
