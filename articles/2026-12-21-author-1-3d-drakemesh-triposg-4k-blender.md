---
name: "写真1枚から3Dアセットを作るツール DrakeMesh、TripoSG の形に元写真の色を4Kで焼き込み Blender で編集できる"
genre: "article"
url: "https://vfx-desk.com/articles/drakemesh"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事にある実行時間・GPUメモリ・作例の品質値は作者の計測または記述で、独立実測ではない。公式READMEも手順と仕様を説明する資料であり、この登録では実機動作や実用性を独立検証していない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136328616854339801"]
fetched_at: "2026-12-25T14:33:28.911175+00:00"
---

# 写真1枚から3Dアセットを作るツール DrakeMesh、TripoSG の形に元写真の色を4Kで焼き込み Blender で編集できる

## テーマ

- 画像1枚から3D形状を生成し、Blenderで編集・テクスチャ投影・書き出しを行うDrakeMeshの紹介。

## 著者の主張

- 記事は、DrakeMeshがTripoSGなどで画像から形状を作り、Blenderで元画像の色を4096pxのUVマップに焼き込めると説明する。作者によると、標準推論先はGoogle ColabのT4で、GLB・BLEND・OBJ・FBX・STL・PLYに出力できる。記事はLinux、Python 3.11以降、Git、uvを必要条件として挙げ、対象1つが遮られずに写った透過PNGを推奨している。

## 裏取り・注意点

- 公式READMEには、Linux・Python 3.11以降などの条件、透過PNGの推奨、Colabでのジョブ送信例、4096px投影、出力形式が記載されている。写真に写らない面は近似され、写真内の影も色に残るとREADMEが説明している。記事中の計測値や作例の評価は作者報告であり、独立実測・実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公式リポジトリREADMEを参照。公式README: https://github.com/JoaquimLegal/DrakeMesh

## 変更履歴

- 2026-12-25: 初回登録
