---
name: "Making Beyond the Diceverse in Blender"
genre: "3d-motion"
url: "https://www.cginerd.com/learn/making-beyond-the-diceverse/"
published: "2026-12-17"
author: "CGI Nerd"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/CGI_Nerd/status/2133562191865639330"]
fetched_at: "2026-12-25T03:22:56.845982+00:00"
---

# Making Beyond the Diceverse in Blender

## テーマ

- BlenderとPythonを使った映像制作の解説。立方体のChecker TextureをEmissionにつなぎ、Texture CoordinateのWindowとObjectを切り替えて移動・回転時の模様を比較する。変形する面ではGeometry NodesのStore Named Attributeで変形前のPositionをPointドメインのVector属性restに保存し、シェーダーのAttributeノードからテクスチャへ渡す手順を紹介する。

## 著者の主張

- 作者は172フレームを調べ、変形前の座標を保存しない比較例では144フレームで目印のリング中央にインクがなく、保存した例では全フレームで中央にインクが残ったと報告している。明度の段階化と滑らかな陰影の混合、余弦関数と閾値によるドット生成、カメラ移動による視差、回転角を540度まで補間する方法も説明している。

## 裏取り・注意点

- 作者本人の記事にノード接続、モディファイアの順序、Pythonの式、診断方法が明記されている。restの保存はSimple Deformの前に置く。シェイプキーの例ではアニメーション前の元メッシュに属性を書き込む必要があると著者は注意している。掲載手順と効果の実用性・再現性は独立検証していない（unverified）。172フレームの集計は著者の報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CGI Nerd「Making Beyond the Diceverse in Blender」2026-12-17。https://www.cginerd.com/learn/making-beyond-the-diceverse/

## 変更履歴

- 2026-12-25: 初回登録
