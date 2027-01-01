---
name: "Nuke 17でGaussian Splatを撮影プレートに合わせ、立体のクリーンプレートを作る手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-g3o2v4jtzje"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "ScanPinの機能、価格、対応環境およびライセンス条件は記事内で紹介された製品ページの記述。独立した動作確認や実用性の実測は行っていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138764081922486674"]
fetched_at: "2027-01-01T07:46:23.315933+00:00"
---

# Nuke 17でGaussian Splatを撮影プレートに合わせ、立体のクリーンプレートを作る手順

## テーマ

- Compositing Academyの動画で紹介された、Nuke 17とGaussian Splatを使う立体クリーンプレートの手順をまとめた記事。撮影プレートに写る人物を、同じ場所のスキャンで隠す例を扱う。

## 著者の主張

- 記事の説明では、PLYのSplatをNukeに読み込み、ScanPinでスキャン上の特徴点と撮影プレート上の対応点を指定して位置を合わせる。色合わせでは、ぼかしたプレート画像をぼかしたSplatレンダーで割って色差を作り、その差をSplatに適用する。人物が色差に混ざる場合は人物のいないフレームを使う。位置情報から作るマットの縁が問題になる場合は、FieldShapeで範囲を作りGeoDeletePointsでSplatを切り抜いてSplatRenderする方法も説明されている。

## 裏取り・注意点

- Foundry公式資料はNuke 17のGaussian Splat対応、SplatRenderの出力、およびFieldShapeをマスクとしてGeoDeletePointsに使う手順を記載している。記事は動画内容を英語の自動字幕などからまとめたものとしており、ScanPinの説明や仕上がりの効果は記事・動画側の記述として扱う。実機での動作や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESKの記事（公開日 2026-12-22）: https://vfx-desk.com/articles/yt-g3o2v4jtzje
Compositing Academy動画: https://www.youtube.com/watch?v=g3o2V4jtZjE
Foundry公式・Gaussian Splat操作: https://learn.foundry.com/nuke/17.0v1/content/comp_environment/splats/manipulating_splats.html
Foundry公式・SplatRender: https://learn.foundry.com/nuke/17.0v4/content/comp_environment/splats/rendering_splats.html

## 変更履歴

- 2027-01-01: 初回登録
