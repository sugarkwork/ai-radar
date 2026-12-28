---
name: "FLiTo-cmf"
genre: "3d-motion"
url: "https://huggingface.co/infosave/FLiTo-cmf"
model: "infosave/FLiTo-cmf"
license: "other"
downloads: 486
likes: 2
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "この配布物の利用条件はHugging Face上で「other」と表示されています。CortiqのREADMEは元のApple FLiToを研究用途のみと説明していますが、このCMF配布物への適用範囲や商用利用条件は確認できません。投稿者のRTX 5060での速度・VRAM・出力品質の報告は独立検証されていません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hiwise_aigc/status/2137155944123605052"]
fetched_at: "2026-12-28T00:42:32.499146+00:00"
---

# FLiTo-cmf

## 出来ること

- 単一画像から3D Gaussian Splatting形式のPLYを生成する。配布元のREADMEでは、入力画像の透明部分で対象物を示すPNGまたはWebPを使い、`cortiq sculpt`でPLYとレンダリング画像を出力する手順が案内されています。

## 目的・背景

- AppleのFLiToをCortiq上で実行するためのCMF形式の重み配布です。投稿者はRTX 5060 8GB環境での実行時間、消費電力、出力の見え方を報告していますが、これらは投稿者自身の測定・所感です。

## 収録ファイル

- 投稿者によると、`FLiTo-1step-f16.cmf`（2.33 GB）が含まれます。

## 実行条件

- 投稿ではCortiq v0.9.73のプリコンパイル版を使い、Vulkanバックエンドで実行したとされています。配布元READMEはCortiqでの実行を案内しています。投稿者のRTX 5060環境や性能値は独立確認されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- CortiqのREADMEにある例：`cortiq sculpt --model FLiTo-1step-f16.cmf --input object.png --output object.ply --render views.png`。複数画像の処理例として`cortiq sculpt --model FLiTo-1step-f16.cmf --input a.png b.png --output out/ --timings`も記載されています。

## 変更履歴

- 2026-12-28: 初回登録
