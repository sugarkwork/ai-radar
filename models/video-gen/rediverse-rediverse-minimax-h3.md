---
name: "ReDiverse-MiniMax-H3"
genre: "video-gen"
url: "https://huggingface.co/ReDiverse/ReDiverse-MiniMax-H3"
model: "ReDiverse/ReDiverse-MiniMax-H3"
license: "other"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community LicenseはEU、英国、韓国、米国を適用地域から除外する。商用売上などに追加条件がある。配布はアクセス条件への同意が必要。ReDiverse-TF併用時の結果はこのLoRA単独の効果として扱えない。"
downloads: 198
likes: 43
created: "2026-11-16"
updated: "2026-12-22"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123561942157828521"]
fetched_at: "2026-12-25T06:53:15+00:00"
---

# ReDiverse-MiniMax-H3

## 出来ること

- MiniMax-H3 Turboの4ステップ動画生成に適用するReDiverse-FT LoRA。作者は初回サンプリングステップだけに適用し、シード間の生成内容の多様性を改善する目的と説明している。モデルカード掲載のVBench DINO多様性はStudent 36.5、FT 44.1、FTとTF併用50.9、Teacher 52.5。作者の報告値。

## 目的・背景

- 作者らは、少ステップ蒸留モデルでは初回ノイズ除去の中間ブロックで活性化の分散が少数の方向に集中し、異なるシードでも構図が似ると分析している。MiniMax-H3ではtransformer_blocks.45を対象とし、教師モデルの活性化をLoRAで回帰する。追加のReDiverse-TFは教師の主成分方向を推論時に注入する別手法。

## 収録ファイル

- 配布一覧にrediverse_ft.safetensors（612 MB）、config.json、README.md、LICENSE、NOTICE、.gitattributesがある。ベース動画モデル一式を含む配布ではない。

## 実行条件

- 動画環境はREADMEでPython 3.12、PyTorch 2.13.0+cu126を指定。MiniMax-H3用にdiffusers 0.40、transformers 5.x系が必要とされる。著者の学習・生成環境は80 GB H100。ffmpegとffprobeはlibx264対応でPATH上に必要。Linux形式の仮想環境手順が掲載され、Windows対応は不明。TF併用では新規プロンプトごとに教師を25回実行し、作者環境で約1 GPU時間を要する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のH-furkan/rediverseを取得し、envs/README.mdに従いvideo環境を準備する。HFの配布条件を確認した上で対象アダプターを配置し、リポジトリルートから `python -m h3.generate --arm rediverse_ft --adapter ReDiverse-MiniMax-H3 --prompt "a corgi running on the beach at sunset" --num-samples 4` を使用する。`--arm rediverse` はFTとTFを併用する。ComfyUI向けは別配布の変換版がある。

## 変更履歴

- 2026-12-25: 初回登録
