---
name: "Refrain"
genre: "image-gen"
url: "https://huggingface.co/0ppxnhximxr/Refrain"
license: "other"
model: "0ppxnhximxr/Refrain"
downloads: 0
likes: 27
created: "2026-12-29"
updated: "2026-12-29"
flags: []
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/sep_is_heim/status/2138105291564523956"]
fetched_at: "2026-12-30T04:39:58Z"
---

# Refrain

## 出来ること

- SnapRefの参照機能を内蔵した画像生成モデル。最大8枚の参照画像を使い、2人のキャラクターや画風を指定できる。作者の評価には衣装変更のケースも含まれる。作者による自動評価では、自由配置・BF16・1パスの条件で両キャラクターが一致したのは74/80例で、Anima Base v1.0＋SnapRef v3は62/80例だった。この評価は独立実測ではなく、衣装の入れ替わりや背景人物を誤判定する可能性がある。

## 目的・背景

- Anima-2.9BとSnapRef v3から蒸留し、参照制御を内蔵したモデル。作者によれば、2人用のDuo経路には人物ペアを使った追加学習が施されている。モデルカードはCircleStone Labs Non-Commercial License v1.2を指定しており、生成物については同ライセンスの2(e)節を確認する必要がある。

## 収録ファイル

- チェックポイントはBF16版（5.79 GB）とFP8版（3.14 GB）の2種類で、どちらか一方を選ぶ。別途Qwen3 0.6BテキストエンコーダーとQwen Image VAEが必要。

## 実行条件

- 作者はComfyUI用ノードとワークフローを案内している。Native FP8実行にはHopper、Triton、互換性のあるPyTorchカーネルが必要で、条件を満たさない場合はAuto設定でBF16にフォールバックする。作者のGH200での測定では、2キャラクター＋6画風参照、1216×832、2パスのNative FP8時に、VRAM使用量のピークは設定により5.20〜10.91 GiBだった。実際の使用量は環境などに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードからチェックポイントを1つ選び、ComfyUI/models/refrain/に配置する。指定されたテキストエンコーダーとVAEもそれぞれのフォルダーに置き、配布ノードとワークフローのZIPを展開してComfyUIに統合する。再起動後にRefrain → Studioを開き、チェックポイントを選択してAuto・2パスから始める。2人を指定する場合はTwo charactersを有効にし、それぞれの画像を渡す。

## 変更履歴

- 2026-12-30: 初回登録
