---
name: "LeapQuant: Efficient Linear Attention with Accurate Recurrent State Quantization"
genre: "article"
url: "https://arxiv.org/abs/2609.38166"
published: "2026-09-29"
flags: ["unverified"]
risk_notes: "性能値は論文著者らの実験報告であり、独立再現ではない。論文の手法・評価をナレッジ記事として掲載するもので、特定の配布物の動作や実用上の再現性は未確認。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/NFT_Chen/status/2120940182178599040"]
fetched_at: "2026-12-08T06:40:40.525498+00:00"
---

# LeapQuant: Efficient Linear Attention with Accurate Recurrent State Quantization

## テーマ

- LeapQuantは、Gated DeltaNetやKimi Delta Attentionなど線形注意機構を使うLLMの再帰状態を低ビット化し、推論時の状態読み書きに伴う計算・メモリ負荷を抑える手法を扱う論文。

## 著者の主張

- 著者らは、トークンごとに状態を量子化せず、複数トークンの窓の終端で一度量子化する方式を提案する。窓内では低ビットの固定状態と高精度でバッファした更新を使って出力を計算し、状態中の大きな外れ値を少数の高精度Compensator Tokensとして保持する。残差を平滑化してから量子化する。論文要旨は、Qwen・Kimi・GLM系列でFP32基準に近い精度、カーネル平均2.05～3.70倍、エンドツーエンド推論1.47倍の高速化を著者らの実験結果として報告している。

## 裏取り・注意点

- 論文本文が手法と実験の出典。上記の速度・精度は著者らが報告した値で、独立測定ではない。X投稿にある4bitの性能、最大4.25倍や最大約2倍などの表現は論文要旨の集計値と条件が異なるため、ここでは論文の要旨に記載された値に限定した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yi Panほか, “LeapQuant: Efficient Linear Attention with Accurate Recurrent State Quantization,” arXiv:2609.38166, v1提出 2026-09-29、確認対象はv3（2026-11-16改訂）。https://arxiv.org/abs/2609.38166

## 変更履歴

- 2026-12-08: 初回登録
