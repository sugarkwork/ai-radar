---
name: "Caladan: Multimodal 3D World Generation"
genre: "article"
url: "https://princeton-computational-imaging.github.io/caladan/"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "性能比較の数値は著者ページ掲載の評価結果であり、独立した再測定ではない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/tokufxug/status/2138086692724912392"]
fetched_at: "2026-12-31T08:42:29.637082+00:00"
---

# Caladan: Multimodal 3D World Generation

## テーマ

- 画像・動画などのセンサー情報と疎な幾何情報を利用し、屋内外の3D世界を複数モダリティで生成するCaladanの研究紹介。

## 著者の主張

- 著者は、レンダリング可能な3D世界の生成を、条件信号から疎な幾何サンプルを生成する部分と、その幾何からシーンを生成する部分に分解すると説明している。ページ掲載の比較では、屋内ScanNet++条件付き評価でFID 44.3、生成時間2.07 s/m²、屋外Waymo評価でFID 27.4、LiDAR FRD 670などを報告し、既存手法に対する改善を主張している。これらは著者による報告値。

## 裏取り・注意点

- 研究ページには、生成の分解方法、評価データセット、比較表が掲載されている。独立した実機・再現検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Caladan研究ページ](https://princeton-computational-imaging.github.io/caladan/) ／ [arXiv論文ページ](https://arxiv.org/abs/2612.32502)

## 変更履歴

- 2026-12-31: 初回登録
