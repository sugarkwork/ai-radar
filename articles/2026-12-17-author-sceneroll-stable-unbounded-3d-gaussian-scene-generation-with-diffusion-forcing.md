---
name: "SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.29054"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。著者リポジトリのREADMEではコード公開は coming soon。評価した距離でのドリフト傾向が、任意の距離での無誤差を保証するわけではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133985647677342096"]
fetched_at: "2026-12-23T09:38:35.194609+00:00"
---

# SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing

## テーマ

- Diffusion Forcingを用いた屋内3D Gaussianシーンの生成・補完・延長。4 mタイルをTRELLISの固定エンコーダで表現し、形状と外観の潜在表現を共有の密なボクセル格子に保持する。

## 著者の主張

- 論文の手法では、トークンごとにノイズレベルを割り当て、半分重なる窓を反対角線順に処理する。重複領域は最後の窓の処理まで部分的なノイズを残し、形状と外観を修正可能にする。学習時にもサンプラー由来のノイズ配置を混ぜる。補完では既知領域のノイズレベルをゼロに設定する。著者らは同じ重みで生成・補完・延長を行い、評価範囲内で距離に伴うドリフトの増加傾向が見られなかったと報告している。

## 裏取り・注意点

- 論文§3と著者のプロジェクトページで手法を確認。§4では3D-FRONTで学習し、ScanNet++の25%または50%を既知領域とする補完を評価している。§4.6によれば現手法は単一階で、間取り図から部屋やドアの配置を指定できない。READMEは論文とコード公開予定を示す。動作の独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日：https://arxiv.org/abs/2612.29054
本文 v1：https://arxiv.org/html/2612.29054v1
著者プロジェクト：https://leokeber.github.io/projects/SceneRoll/
著者README：https://github.com/LeoKeber/SceneRoll

## 変更履歴

- 2026-12-23: 初回登録
