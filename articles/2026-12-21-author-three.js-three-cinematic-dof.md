---
name: "Three.js 用ライブラリ three-cinematic-dof の被写界深度とボケ設定解説"
genre: "article"
url: "https://vfx-desk.com/articles/three-cinematic-dof"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2136348783818809583"]
fetched_at: "2026-12-25T11:16:28.260691+00:00"
---

# Three.js 用ライブラリ three-cinematic-dof の被写界深度とボケ設定解説

## テーマ

- Three.js の 3D シーンに被写界深度とレンズ風のボケを加える three-cinematic-dof の導入・設定解説。

## 著者の主張

- 記事は、焦点距離・F値・ピント位置・絞り羽根の枚数を指定してボケの形を調整でき、設定値を動かしてピント送りを作れると説明している。npm から導入し、シーンの描画結果と奥行きを lensBlur に渡すコード例を掲載。半解像度設定や LensQuality による画質調整にも触れている。これらは記事および参照された README の説明であり、独立した実機検証結果ではない。

## 裏取り・注意点

- 記事の公開日はページ上で 2026-12-21 と確認。対象ライブラリの公式 GitHub README には Three.js r187、透視投影カメラ、WebGPURenderer が必要とあり、WebGPU または WebGL 2 に対応すると記載されている。README のコード例は focusDistance: 4、focalLength: 85、fStop: 1.4、bladeCount: 6 を指定し、focusDistance と fStop を実行中に変更する例も示す。半透明レイヤーは別合成が必要で、隠れた部分の描写は推定、小さな光源のちらつきや細い遮蔽物のアーティファクトがあり得る。またフレームレート目標は保証されない。公式 README の記述を確認したが、実機での動作や性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/three-cinematic-dof
公式 README: https://github.com/kajukabla/three-cinematic-dof

## 変更履歴

- 2026-12-25: 初回登録
