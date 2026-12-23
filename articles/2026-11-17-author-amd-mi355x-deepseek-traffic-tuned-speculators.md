---
name: "AMD MI355X上のDeepSeek推論を高速化するTraffic-tuned Speculators"
genre: "model-serving"
url: "https://x.com/i/article/2122759644397674496"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "1,129 output tokens/s（P90）は著者による報告で、独立検証されていない。対象構成は4基のMI355Xとlong-context agentic workloadであり、別のトラフィックや構成で同じ性能が得られることは確認できない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Av1dlive/status/2122785052019106278"]
fetched_at: "2026-12-23T05:23:41.976142+00:00"
---

# AMD MI355X上のDeepSeek推論を高速化するTraffic-tuned Speculators

## テーマ

- DeepSeek-V4.1-Flashの推論で、トラフィックに合わせた投機的デコーディング用drafterとGPU実行最適化を組み合わせる方法。

## 著者の主張

- 著者は、顧客トラフィックでdrafterを訓練して提案トークンの受理率を高め、提案長を5から7トークンに伸ばしたと説明する。7トークン設定には安定性修正も含めたという。さらにmHCやprojectionなどの中間処理を融合し、all-reduce通信と計算を融合したと述べる。著者の報告では、DeepSeekの元の主モデル重みを使い、4基のAMD Instinct MI355X、long-context agentic workloadでP90出力速度1,129 tokens/sを達成した。これらは著者による構成・性能の主張である。

## 裏取り・注意点

- 著者の記事本文には、traffic-tuned drafterの訓練、提案長の変更、安定性修正、演算融合の説明がある。投機的デコーディングでは、drafterが複数トークンを提案し主モデルが検証するため、提案長を増やすだけでは追加の計算コストに見合う速度向上を保証しない、と著者自身が説明している。1,129 tokens/sは記事内の著者報告であり、独立実測ではない。P90やワークロードの条件が異なる環境への一般化は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hassan Akbari（Sciforium）によるX記事。原文で、顧客トラフィックを用いたdrafter訓練、5から7トークンへの提案長変更、4基のMI355XでのP90 1,129 output tokens/sを説明。

## 変更履歴

- 2026-12-23: 初回登録
