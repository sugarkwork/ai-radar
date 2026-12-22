---
name: "SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos"
genre: "article"
url: "https://arxiv.org/abs/2612.26210"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "精度とコストは著者の評価結果。独立した再現性は未確認。約3分の1という値は評価条件に依存し、論文では出力トークンに重みを付けたコスト指標も使用している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134125335277178947"]
fetched_at: "2026-12-22T14:31:58.331360+00:00"
---

# SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos

## テーマ

- 単眼動画の空間質問に対し、関連するフレームを選び、簡略化した3Dシーンを構築し、質問に適した視点の画像を視覚言語モデルに渡す手法。

## 著者の主張

- 追加学習を必要としない構成を提案。ReVSIとMMSI-Video-Benchで、GPT、Gemini、Qwen系モデルを用いた直接動画QAより高い精度と、おおむね3分の1の推論コストを報告している。

## 裏取り・注意点

- 論文では、物体の観測を統合して共通座標系に簡略形状を配置し、固定コンパイラでBlenderシーンを構築する。コスト指標は入力トークン数と出力トークン数の5倍の和を全呼び出しで集計したもの。実際の請求額や他のモデルでの改善率は保証されない。実装・評価は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2612.26210) · [論文HTML](https://arxiv.org/html/2612.26210) · [著者のプロジェクトページ](https://visionary-laboratory.github.io/SceneCompiler/)

## 変更履歴

- 2026-12-22: 初回登録
