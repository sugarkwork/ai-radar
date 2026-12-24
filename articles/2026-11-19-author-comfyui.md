---
name: "ComfyUIで複数人物を入れ替える動画ワークフローの紹介"
genre: "article"
url: "https://www.reddit.com/r/comfyui/comments/1xzrra6/put_yourself_into_any_dance_video_swap_up_to_5/"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "処理時間・品質・人物追跡の挙動は投稿者の報告で、独立した実測や再現確認はない。投稿者自身も、人物が近接する場合などの制限を挙げている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2123254845927047359"]
fetched_at: "2026-12-24T14:23:02.475961+00:00"
---

# ComfyUIで複数人物を入れ替える動画ワークフローの紹介

## テーマ

- ComfyUI上でMiniMax H3とRemake LoRAを使い、動画中の複数人物を別のキャラクターに置き換えるワークフローの紹介。投稿者は最大5人の置き換え例を示している。

## 著者の主張

- 投稿者の説明では、キーフレーム用ワークフローで元動画と人物ごとの参照画像を読み込み、人物の対応と短い説明文を指定する。SAM3.1で人物を追跡し、人物が交差・重なる場面を選んでキーフレームを作成し、その計画を使ってDirectorがRemake LoRAで描画する。参照画像と説明文が食い違うと対象人物を誤ることがあるため、画像に沿った簡潔な説明を勧めている。投稿者は26秒の動画について、キーフレーム準備約2.5分、RTX 5090での描画29分と報告。

## 裏取り・注意点

- 投稿本文に上記の手順、設定、投稿者報告が記載されている。投稿者はRemakeの対応解像度を1664×960、960×1664、または2560×1472とし、人物が密集する場合などの制限も挙げている。これらの性能・品質・機能の記述は投稿者の説明であり、独立検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://www.reddit.com/r/comfyui/comments/1xzrra6/put_yourself_into_any_dance_video_swap_up_to_5/
投稿で案内されているノードの公式リポジトリ: https://github.com/1113800942/comfy-h3md-director

## 変更履歴

- 2026-12-24: 初回登録
