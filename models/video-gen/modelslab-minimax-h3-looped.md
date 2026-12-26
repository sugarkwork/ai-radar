---
name: "MiniMax-H3-Looped (Looped-H3 v2.1)"
genre: "video-gen"
url: "https://huggingface.co/ModelsLab/MiniMax-H3-Looped"
model: "ModelsLab/MiniMax-H3-Looped"
license: "other"
downloads: 0
likes: 19
created: "2026-12-25"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADMEにある開発元の報告で、独立した再測定は未確認。利用条件は上流モデルのライセンスにも依存する可能性があるため、実際の利用前に各モデルの条件を確認してください。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136641074026496350"]
fetched_at: "2026-12-26T10:09:21.637699+00:00"
---

# MiniMax-H3-Looped (Looped-H3 v2.1)

## 出来ること

- 開発元のREADMEは、テキストから動画と32 kHzステレオ音声を生成し、任意の静止画を起点にした動画生成もできると説明しています。`lock_first_frame` による先頭フレーム固定オプションも記載されています。これらの機能・効果は開発元の説明です。

## 目的・背景

- READMEによると、MiniMax-H3の一部ブロックを反復利用する構成と音声生成処理を組み合わせ、4ステップ生成の速度を保ちながら音声品質やフレーム整合性を改善することを狙ったモデルです。README掲載のB200ベンチマークでは、約5.17秒の動画生成時間をpi-H3 1.5の18.0秒、Looped-H3の27.9秒、28ステップTeacherの90.0秒と報告しています。音声認識評価も同じ表にありますが、いずれも開発元の報告値です。

## 収録ファイル

- READMEは、Hugging Faceの単一チェックポイントにSingularity V3ベース、pi-H3 1.5の精細化差分、動画VAE、32 kHzステレオ音声VAE、Qwen3-VLエンコーダー、LoopedH3V2Adapterをまとめていると説明しています。モデル一式のサイズは投稿者が85.2 GBと記載しています。

## 実行条件

- READMEに記載の導入手順は、リポジトリをcloneし、`requirements.txt` と `Lakonik/LakonLab` をインストールする方法です。READMEはベンチマーク環境として1台のB200を示していますが、必要VRAM、対応OS、他のGPUでの実行可否、ComfyUI対応は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、`python infer.py --prompt "..." --loops 3 --out 出力.mp4` でテキストから生成します。画像を起点にする場合は `--still first_frame.png` を加え、先頭フレーム固定には `--lock-first-frame` を指定します。Python APIでは `LoopedH3Pipeline.from_pretrained("ModelsLab/MiniMax-H3-Looped")` を使う例があります。

## 変更履歴

- 2026-12-26: 初回登録
