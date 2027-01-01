---
name: "NukeでLTX Compositingを使う仮合成の手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-izfvb0o4ud0"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "動画の仕上がりと処理時間は記事・動画での報告で、独立実測ではない。LTX APIの利用規約と出力の商用利用条件は記事で未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138765012189770011"]
fetched_at: "2027-01-01T07:46:14.279903+00:00"
---

# NukeでLTX Compositingを使う仮合成の手順

## テーマ

- NukeからLTXのAlpha GenとCompositingを使い、前景を背景候補ごとに仮合成する手順。記事では俳優2人のマット作成、背景への合成、照明や環境を指定したCompositing、複数背景への反復を紹介している。

## 著者の主張

- 記事が紹介するEran Dinurの動画では、処理後に前景の明るい縁が目立たなくなり、肌や服の色が倉庫の背景になじんだとDinurが評価している。本人は全面的なリライティングではないとも説明している。これは動画の作者による評価で、独立した画質検証ではない。

## 裏取り・注意点

- 記事は動画の自動字幕と画面をもとにした手順解説で、LTX APIでの処理は行っていない。LTX公式API文書にも、編集ソフトで要素の大きさ・位置・タイミングを決めたラフ合成を単一動画として渡し、カメラが動く場合は要素をトラッキングする手順が記載されている。プロンプトでは要素、照明、影や反射などを説明する。公式文書は高速な動きや複雑なオクルージョンでアーティファクトが生じうるとしている。記事中の処理時間は動画での報告値で、他の素材での時間は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/yt-izfvb0o4ud0
LTX公式Video Compositing API文書: https://docs.ltx.io/api-documentation/api-reference/async-video-generation/submit-video-compositing
LTX公式料金表: https://docs.ltx.io/pricing

## 変更履歴

- 2027-01-01: 初回登録
