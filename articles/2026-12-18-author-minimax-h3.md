---
name: "MiniMax H3で全身動画の顔を保つための設定と補正"
genre: "article"
url: "https://www.reddit.com/r/comfyui/comments/1ynt9x3/how_are_you_guys_getting_clean_fullbody_shots/"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2134101748067541287"]
fetched_at: "2026-12-22T15:00:02.244087+00:00"
---

# MiniMax H3で全身動画の顔を保つための設定と補正

## テーマ

- MiniMax H3を使った歌唱シーンの全身動画生成で、顔の細部や表情を維持するための設定と二段階補正の検討。

## 著者の主張

- 投稿者Sea-Stand-5680はComfyUIでH3 Ref2VA INT8、HyperFlow 8 steps、576×1024、24 fpsを使用。顔の複数角度の画像と分離したボーカルを入力し、生成後に曲を戻す。歌唱のリップシンクを評価する一方、引きの画角では目の形がフレーム間で変わると報告している。FaceRefine Plusを22フレームに試し、384×384の顔クロップ、6 steps、res_multistep、denoise 0.30で目は改善したと述べる。肌の平滑化と表情の減少も報告している。

## 裏取り・注意点

- 別の投稿者は2 MPの参照画像と生成解像度、INT8基本モデル14 steps、低動作の顔にはFaceRefine Plus、高動作にはfast deropeを提案。denoise 0.25～0.45もコメントでの提案値。これらは利用者の経験談で、独立実測や品質保証はない。顔補正による口の動きへの影響は未確認。実用性・再現性は未検証（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [元投稿とコメント](https://www.reddit.com/r/comfyui/comments/1ynt9x3/how_are_you_guys_getting_clean_fullbody_shots/)・[Reddit公開JSON](https://www.reddit.com/r/comfyui/comments/1ynt9x3/how_are_you_guys_getting_clean_fullbody_shots/.json)

## 変更履歴

- 2026-12-22: 初回登録
