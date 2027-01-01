---
name: "Houdini用プラグイン Bulgot 1.0：泡シミュレーションの仕組みと基本手順"
genre: "article"
url: "https://vfx-desk.com/articles/i-built-a-gpu-solver-for-realistic-bubbles-in"
published: "2026-12-22"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138690553030246618"]
fetched_at: "2027-01-01T07:31:41.488574+00:00"
---

# Houdini用プラグイン Bulgot 1.0：泡シミュレーションの仕組みと基本手順

## テーマ

- Houdini用プラグイン Bulgot 1.0で、液体中の泡をシミュレーションする仕組みと基本操作を紹介する記事。泡を実寸の閉じた形状で作り、Solverで計算し、ポイント出力をメッシュ化して描画する流れを扱う。

## 著者の主張

- 記事は、基本構成をSphere、Bulgot Solver、File Cacheとして説明する。半径0.013 mのSphereをSolverの最初の入力につなぎ、フレーム1から計算し、File Cacheで保存する。出力はポイントで、VDB from Particlesなどでメッシュ化する。泡の発生方法、静止・移動・変形コライダー、Turbulence・Flow・ベクトルVDB、液体と気体の密度・表面張力の設定も解説している。著者は、水と空気の値ではサブステップ数を増やす必要があると述べている。

## 裏取り・注意点

- 記事本文に記載された手順・仕様は記事著者の説明として扱う。著者は計算時間とメモリ使用量を手元で計測していない。動作条件や価格などの変動しうる情報は、記事の記載時点の情報として読む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文、公開日、手順の出典：[VFX DESK — Bulgot Houdini の泡ソルバー](https://vfx-desk.com/articles/i-built-a-gpu-solver-for-realistic-bubbles-in)

## 変更履歴

- 2027-01-01: 初回登録
