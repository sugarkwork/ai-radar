---
name: "PLATEAU × Blender × Museで実在空間を映像にする。自動化の中身と応用の入口"
genre: "3d-motion"
url: "https://zenn.dev/nakanishitf/articles/5c563606266e0c"
published: "2026-11-09"
flags: []
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/ra0kley/status/2120641491005759617"]
fetched_at: "2026-12-20T21:07:09.024150+00:00"
---

# PLATEAU × Blender × Museで実在空間を映像にする。自動化の中身と応用の入口

## テーマ

- PLATEAUのCityGMLをOBJに変換し、Blenderで基準画像を描画して動画生成に利用する手順。八王子キャンパスと渋谷の制作例を扱う。

## 著者の主張

- 著者によると、Museが外部処理を組み立て、Pythonで形状を変換し、Blenderのbpyでシーンを構築した。手動経路ではPLATEAU GIS ConverterでOBJを出力し、MTL・画像とともにBlenderへ読み込む。材質、照明、カメラを設定してPNGを保存し、画像参照対応の動画生成サービスへ入力する。生成結果の始点・中間・終点で建物や道路の変形を確認し、クリップを編集する。

## 裏取り・注意点

- unverified。掲載手順全体の実用・再現性は独立確認していない。公式配信資料でCityGMLの提供とリソースURLの説明を、Blender公式マニュアルでカメラの視点合わせを確認した。著者は保存済みキャンパスデータではLOD2を確認できなかったと報告し、八王子市全体への一般化を訂正している。生成結果の空間的正確さやLOD2による改善効果は保証されない。Museの継続生成API仕様も著者は未確認としている。データセットごとの利用条件を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [T.N.の制作記事](https://zenn.dev/nakanishitf/articles/5c563606266e0c)・[PLATEAU CityGML配信仕様](https://docs.plateauview.mlit.go.jp/datasets/citygml/)・[Blender公式 Align Active Camera to View](https://docs.blender.org/manual/en/5.4/editors/3dview/navigate/align.html)

## 変更履歴

- 2026-12-20: 初回登録
