---
name: "MiniMax-H3 People & Vehicle Removal LoRA"
genre: "video-gen"
url: "https://huggingface.co/jialidddh/MiniMax-H3-People-Vehicle-Removal-LoRA"
model: "jialidddh/MiniMax-H3-People-Vehicle-Removal-LoRA"
license: "other"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community Licenseの条件が適用され、標準の地域許諾はMiniMaxから別途許可がない限りEU・英国・韓国・米国を除外すると配布元が記載。地域条件を含む利用可否はライセンス原文で確認が必要。"
downloads: 231
likes: 13
created: "2026-11-15"
updated: "2026-11-15"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wildmindai/status/2124976395776614763"]
fetched_at: "2026-12-27T17:48:39Z"
---

# MiniMax-H3 People & Vehicle Removal LoRA

## 出来ること

- MiniMax-H3 Ref2VA向けのLoRA。作者は、人物・車両を除去した背景動画を、透視投影および360°パノラマのシーンから生成する用途として公開している。

## 目的・背景

- 作者によると、パノラマ動画再構成クリップと透視投影の除去ペアを併用して学習し、透視投影での除去能力をパノラマへ転移させつつ、パノラマ動画生成能力を保つことを意図している。360°除去のペア教師データは使わず、タスク転移でパノラマ除去を行う構成。

## 収録ファイル

- BF16形式、rank 32、約125 MiBと記載されたLoRA重み v1（step 1000）。配布ファイルページでは131 MBと表示されている。学習用メディアと疑似クリーンターゲットは再配布されていない。

## 実行条件

- BF16のMiniMax-H3 Ref2VAベースモデルとDiffSynth-StudioのH3推論例を使い、LoRAを読み込む手順が掲載されている。推奨値はLoRA strength 1.0、CFG 1.0、50 sampling steps、107 frames・24 fps。パノラマ出力は960×480、透視投影出力は832×480。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- DiffSynth-Studioの`minimax_h3_audio_video`から`ModelConfig`を読み込み、`pipe.load_lora(pipe.dit, ModelConfig(path="MiniMax-H3-People-Vehicle-Removal-Ref2VA-v1-step1000.safetensors"), alpha=1.0)`で適用する例が配布元に掲載されている。参照画像を時間順にQwenとVAEへ渡し、除去指示を含むプロンプトを使用する。配布元の比較では、入力は疎な3枚の参照フレーム。

## 変更履歴

- 2026-12-27: 初回登録
