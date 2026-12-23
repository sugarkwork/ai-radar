---
name: "Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression"
genre: "article"
url: "https://arxiv.org/pdf/2612.27983"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "Galaxy S25上の性能値とOOM回避は論文著者による評価報告であり、独立した実測・再現確認はしていない。実用環境での再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135492611779772584"]
fetched_at: "2026-12-22T23:49:50.758564+00:00"
---

# Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression

## テーマ

- スマートフォンなどでLLM推論とゲーム等のアプリを同時実行する際の資源競合に対し、KVキャッシュ圧縮ポリシーを適応的に選び、圧縮による品質低下が大きいと予測した場合は圧縮を拒否するARGUSを扱う論文。

## 著者の主張

- 著者らは、品質コスト関数（QCF）で圧縮ポリシーによる品質損失を予測し、実行時にポリシーを選択すると説明している。論文では、Galaxy S25でQwen2.5-1.5BとPUBGを同時実行した8Kコンテキストの評価として、llama.cppの37.5 FPSに対しARGUSで89.1 FPS、デコード時間はllama.cppの0.56倍、QCF選択のオーバーヘッドは最大0.5%と報告。また、メモリ圧迫時のOOM終了を防いだとしている。いずれも論文著者による評価結果。

## 裏取り・注意点

- 論文本文で大学所属、手法、評価環境、投稿にある主要数値を確認した。掲載対象は配布物ではなく論文記事。論文の評価結果は独立実測ではなく、実用環境での再現性も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://arxiv.org/pdf/2612.27983

## 変更履歴

- 2026-12-23: 初回登録
