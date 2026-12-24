---
name: "ClipoホームページのBlenderからThree.jsへの3D制作・最適化手順"
genre: "article"
url: "https://tympanus.net/codrops/2026/12/23/clipo/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "処理手順と性能値はClipo制作チームによる記事内の説明・報告であり、独立した再現確認は行っていない。記載された性能値は記事の測定環境に依存する。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/blueskoo/status/2135905448859725973"]
fetched_at: "2026-12-24T03:56:53.805113+00:00"
---

# ClipoホームページのBlenderからThree.jsへの3D制作・最適化手順

## テーマ

- BlenderのGeometry Nodesで設計した3Dシーンを、メッシュとして書き出す代わりにPythonでJSONのレシピとして出力し、Three.jsで形状とアニメーションを再構築するClipoホームページの制作事例。座標系とカメラの整合、複数シーンの描画、負荷の計測と最適化も扱う。

## 著者の主張

- 著者らは、形状ではなくレシピを出力することで、ウェブ上で動きとインタラクションを維持しつつデータを小さくできると説明している。記事ではヒーローシーンがgzip後63 KB、制作環境でGPU時間約3 ms/フレームなどの性能値も報告されている。

## 裏取り・注意点

- 記事には具体的な手順とコード断片が掲載されており、Blender内のPythonスクリプトがGeometry Nodesの入力値、制御点、キーフレーム、カメラなどをJSON化し、ウェブ側で同じ数式をTypeScriptに移植する構成を説明している。BlenderのZ-up座標をThree.jsのY-up座標へ変換する方法、カメラ視野角の合わせ方、単一Canvasとscissor描画、ジオメトリのバッファ更新なども記載。内容は記事の著者・制作チームによる説明で、独立した再現・実機検証は未確認。性能結果は記事記載の環境に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Chien Pham, “From Blender to the Browser: The Paper, Ribbons and 3D Behind Clipo’s Homepage,” Codrops, 2026-12-23. https://tympanus.net/codrops/2026/12/23/clipo/

## 変更履歴

- 2026-12-24: 初回登録
