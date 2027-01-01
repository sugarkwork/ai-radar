---
name: "TOPIC 32｜PLATEAUを使った映像作品を作る【前編】LOD3モデルのディテールアップと物理シミュレーション［1/2］｜シーンを作る"
genre: "article"
url: "https://www.mlit.go.jp/plateau/learning/tpc32-1/"
published: "2025-03-31"
flags: ["unverified"]
risk_notes: "記事で示す例はBlender 4.2 LTSと京都市の対象地域・データを使った制作手順です。異なる地域のLOD・データ内容や別バージョンで同様に再現できるかは未確認です。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2138432288111370334"]
fetched_at: "2027-01-01T21:50:29.307852+00:00"
---

# TOPIC 32｜PLATEAUを使った映像作品を作る【前編】LOD3モデルのディテールアップと物理シミュレーション［1/2］｜シーンを作る

## テーマ

- Project PLATEAUの3D都市モデルをBlenderに読み込み、映像向けに整理してシーンを作る手順を解説する公式チュートリアル。京都市のLOD3モデルを例に、都市モデルの変換・読み込み、メッシュの整理、不要部分の削除、カメラ配置、HDRIによる環境光設定を扱います。

## 著者の主張

- 記事では、Unity用PLATEAU SDKから都市モデルをOBJ形式でエクスポートし、Blenderで読み込む手順を紹介しています。OBJは地物種別ごとに形状をまとめる形式で、建物単位の操作が不要な今回の用途に使ったと説明しています。Blender側では、Z軸を上方向に設定し、視点のクリッピング範囲を調整します。編集作業では、Merge by Distanceで頂点を結合し、Tris to Quadsで三角形を四角形に変換する手順や、任意の有償アドオンInstant Cleanの設定例を説明。最後にPoly Havenの「Dam Wall」HDRIをWorldのEnvironment Textureに接続する設定を示しています。著者は、LOD3が窓やドアなどを含む詳細な形状であり、環境光を加えた表示例でリアルな質感が得られると述べています。

## 裏取り・注意点

- 記事自体が国土交通省のPLATEAU公式サイトで公開された具体的な手順の一次資料です。記事記載の環境はBlender 4.2 LTSで、京都市の先斗町周辺のデータ例を使用しています。PLATEAU SDK for UnityまたはPLATEAU GIS Converterを介したOBJ変換方法に触れています。著者が説明する制作例・見た目の効果は独立した実測ではありません。異なる地域や版での再現性は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [国土交通省 Project PLATEAU公式チュートリアル](https://www.mlit.go.jp/plateau/learning/tpc32-1/)

## 変更履歴

- 2027-01-01: 初回登録
