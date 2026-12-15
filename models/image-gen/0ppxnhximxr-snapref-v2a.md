---
name: "SnapRef v2a"
genre: "image-gen"
url: "https://huggingface.co/0ppxnhximxr/snapref-v2a"
model: "0ppxnhximxr/snapref-v2a"
license: "other"
flags: ["unverified"]
risk_notes: "カード記載の手順・性能説明は独立した実機検証ではない。作者掲載の評価は64ケース×2 seedの固定評価で、指標は構図・ポーズ・照明・顔検出の影響を受ける。顔が明るい参照画像で顔の細部を再現しにくい場合や、小物・襟・細かい模様が変わる場合があるとカードに記載。重みは非商用ライセンス。"
downloads: 20196
likes: 75
created: "2026-11-08"
updated: "2026-12-05"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2120322365322154121"]
fetched_at: "2026-12-15T08:13:41Z"
---

# SnapRef v2a

## 出来ること

- 公式モデルカードは、Animaにキャラクター画像を参照させ、別の場面を生成する用途を説明している。Character & Styleモードでは参照画像から外見と画風を引き継ぎ、Characterモードではキャラクターを参照から得て画風をプロンプトで指定する。複数の同一キャラクター画像や画像ごとの重みも扱える。カード掲載の作者評価では、固定評価が64ケース×2 seedで行われている。これは掲載元の評価であり、独立した実測ではない。

## 目的・背景

- キャラクターの外見を参照画像から指定し、場面やポーズをプロンプトで変えるためのAnima向けアダプター。作者は参照画像の髪・目・服装が新しいポーズにも引き継がれると説明している。カードは、明るすぎる顔画像では顔の細部の再現が難しい場合があること、細かなアクセサリーや模様などが変わる場合があることも記載している。

## 収録ファイル

- モデルカードのファイル一覧には、アダプター重み snapref_v2a.safetensors、任意のFP8版 snapref_v2a_fp8.safetensors、ComfyUIノード、v2a用ワークフロー6点、図版、チェックサム、LICENSE.md、NOTICE.txtが記載されている。通常版は約382 MB、FP8版は約195 MB。重みはCircleStone Labs Non-Commercial License v1.2に基づく非商用利用のみ。

## 実行条件

- 最新のComfyUI、Anima base v1.0とそのテキストエンコーダーおよびVAEが必要。モデルカードは、一般的なLoraLoaderやDiffusersパイプラインからの読み込みはサポート対象外と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順：1) ComfyUIにAnima base v1.0、テキストエンコーダー、VAEをインストールする。2) リポジトリの comfyui/snapref/ を ComfyUI/custom_nodes/snapref/ にコピーしてComfyUIを再起動する。3) snapref_v2a.safetensors を ComfyUI/models/loras/ に置く。4) workflows/snapref_v2a_simple.json を開き、SnapRefノードで参照画像を選んで実行する。場面を記述するプロンプトを入力できる。複数参照は簡易ノードの画像枠追加、またはAdvancedワークフローで設定する。

## 変更履歴

- 2026-12-15: 初回登録
