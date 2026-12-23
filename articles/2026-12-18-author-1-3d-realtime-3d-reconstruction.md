---
name: "動画1本から色付き3Dメッシュを作る realtime-3d-reconstruction の手順解説"
genre: "article"
url: "https://vfx-desk.com/articles/realtime-3d-reconstruction"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "実機での動作と再現性は未確認。記事中の精度・速度・比較結果はリポジトリ作者の計測として紹介されており、独立した実測ではない。READMEとの照合では、記事の「.glb と .ply」は一致する一方、READMEの説明上 glTF と明記される出力は .glb。READMEにある Python バージョン要件は取得した範囲で確認できず、記事記載の Python 3.10 以上はこの記事の記述として扱う。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135273291984326883"]
fetched_at: "2026-12-23T23:46:54.783402+00:00"
---

# 動画1本から色付き3Dメッシュを作る realtime-3d-reconstruction の手順解説

## テーマ

- 普通のRGB動画から色付き3Dメッシュを作る Python ツール realtime-3d-reconstruction の仕組みと実行方法。記事は、動画を読み進めながらメッシュを足し、Blenderやブラウザで開ける .glb と .ply に書き出すと説明している。

## 著者の主張

- 記事が紹介する手順は、依存関係を入れ、`python -m recon3d video my_room.mp4 --hfov 68 --out results/room --video` を実行するもの。`--hfov`には撮影カメラの水平画角を指定する。記事は撮影時に横方向へ動いて視差を作ること、歩く速さで20〜60秒撮ること、何もない壁を避けることを勧めている。READMEでは処理に単眼SLAM、Depth Anything V2による深度推定、深度の整合、複数視点の整合性フィルタ、TSDF融合を使うと説明。コードはMITとされるが、READMEでは既定のBaseモデルとLargeモデルの重みはCC-BY-NC-4.0、SmallモデルはApache-2.0で、商用利用時は`--model small`を案内している。記事が載せる精度・速度の数値は、作者によるTUM RGB-Dデータでの計測報告。

## 裏取り・注意点

- 対象リポジトリの公式READMEを確認。動画入力のコマンド、`--hfov`、出力される`.glb`と`.ply`、撮影の助言、モデルのライセンス区分は記事の説明と概ね整合する。READMEはPython 3.10以上という要件を確認できる範囲に記載していないため、その要件は記事の記述として示す。READMEはTUM RGB-Dの2シーンでの作者計測と制約（単眼ゆえの任意スケール、細部や遠景の平滑化、長い軌跡でのドリフト）を記載している。一般のスマートフォン動画での動作や記事の手順の再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手順・記事中の説明）：https://vfx-desk.com/articles/realtime-3d-reconstruction
対象リポジトリの公式README（コマンド、出力、処理概要、制約、モデル重みのライセンス）：https://github.com/amitkuma-1234/realtime-3d-reconstruction

## 変更履歴

- 2026-12-23: 初回登録
