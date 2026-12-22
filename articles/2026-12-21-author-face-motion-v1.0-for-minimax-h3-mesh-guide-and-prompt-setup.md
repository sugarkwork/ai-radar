---
name: "Face Motion v1.0 for MiniMax H3: mesh guide and prompt setup"
genre: "video-gen"
url: "https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/face-motion.md"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "元投稿の疑問にあるMMH3 Imageとの互換性は、この記事では確認できません。記事の手順はMiniMax H3 Ref2VA向けであり、MMH3 Imageでの動作や実用性は未確認です。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SlipperyGem/status/2135152218009739644"]
fetched_at: "2026-12-22T21:14:43.321875+00:00"
---

# Face Motion v1.0 for MiniMax H3: mesh guide and prompt setup

## テーマ

- MiniMax H3 Ref2VA向けFace Motion v1.0の使い方。記事は、参照画像の人物に動画の表情・視線・頭部の動きを反映させるため、元動画をGNM v4の頭部メッシュに変換してガイドとして使う方法を説明しています。

## 著者の主張

- 著者によると、384p版は人物ごとに色を分けたメッシュ（ComfyUI-MFMの`per_person`）、512p版は全員同色のメッシュ（`gnm_studio`）に対応します。両版に小型化した`fro98`と学習時のrank-32 `full`があり、まず`fro98`を試し、メッシュが残る・細部が落ちる場合に`full`と比較するよう案内しています。著者は実験的なLoRAと位置付け、実写の人間の顔向けで、アニメ等ではうまく動かない可能性が高いと述べています。

## 裏取り・注意点

- 記事本文には準備手順があります。ComfyUI-MFM 0.9.0以降とGNM workerを導入してComfyUIを再起動し、Mesh Pickerで追跡する人物を選び、LoRAに応じた`color_mode`を設定します。まばたき・遮蔽・位置変化時の重ね表示と口の動きを確認し、元動画のフレームレートで`mesh_only`ガイドを使います。記事は、初回利用時にGNMとSAM 3.1のモデルがダウンロードされるとも説明しています。これらは記事に書かれた手順・説明であり、独立した実機検証ではありません。対象記事は動画向けRef2VAのFace Motionを扱っており、元投稿にあるMMH3 Imageとの互換性は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事と同じHugging FaceリポジトリのREADMEは、Face MotionがComfyUI-MFMで生成した頭部メッシュを使うこと、384pと512pで想定するメッシュ表現が異なること、結果が実験的であることを説明しています。記事の手順や著者による性能説明を、独立した動作確認やMMH3 Image対応の証明として扱っていません。

## 変更履歴

- 2026-12-22: 初回登録
