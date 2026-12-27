---
name: "TSIR: Ray-Traced Triangle Splats for Inverse Rendering"
genre: "article"
url: "https://arxiv.org/abs/2611.27030"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "研究論文に記載された手法・実験結果であり、実用環境での再現性や制作パイプラインへの適用は未確認。Blender用アドオンや汎用配布素材としての提供は確認できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124853220791185458"]
fetched_at: "2026-12-27T12:40:38.432292+00:00"
---

# TSIR: Ray-Traced Triangle Splats for Inverse Rendering

## テーマ

- TSIR（Ray-Traced Triangle Splats for Inverse Rendering）は、複数視点画像から再照明可能な三角形スプラットを再構成する逆レンダリング手法。

## 著者の主張

- 論文では、学習可能な頂点シェーディング法線を持つ不透明な三角形スプラットを準備し、その表面を直接トレースして材料を推定する二段階方式を提示している。材料推定には直接照明と間接反射のモンテカルロ積分を用い、アンチエイリアス処理も扱う。著者らは評価した比較手法より高い再照明品質、スーパーサンプリングより効率的なアンチエイリアスを報告している。

## 裏取り・注意点

- 手法の説明と比較結果は著者らの論文に基づく報告で、独立した実測や実機での再現確認ではない。これは研究手法の資料であり、Blender対応、書き出し形式、リトポロジー、ゲームエンジン向け出力を示す配布物としては確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文概要・提出履歴。

## 変更履歴

- 2026-12-27: 初回登録
