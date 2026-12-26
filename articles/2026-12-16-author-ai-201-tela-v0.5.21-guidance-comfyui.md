---
name: "生成AI研究室(201) tela v0.5.21——動画延長・音声生成・guidance・ComfyUI連携の手順"
genre: "article"
url: "https://make-profit.net/2026/12/15/genai-lab-201-tela-v0-5-21-dec-14-59-commits-in-2-days-extend-seamless-video-audio-continuation-dub-lossless-video-to-audio-guidance-cfg-zero-star-apg-tcfg-slg-unpruned-comfy-org-checkpoints-hf-civita/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事の技術説明と性能・挙動の記述は、記事中で参照される作者側文書に基づく。この記事自体では実機検証していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132580251633164743"]
fetched_at: "2026-12-26T13:45:24.917797+00:00"
---

# 生成AI研究室(201) tela v0.5.21——動画延長・音声生成・guidance・ComfyUI連携の手順

## テーマ

- tela v0.5.21のCLI利用方法を、動画・音声の延長、動画への音声生成、guidance設定、checkpointとモデルURLの指定、ComfyUIノード連携などの変更点と具体例で紹介する記事。

## 著者の主張

- 記事は `--extend <動画>[:<フレーム数>][:at=<位置>][:no-audio][:soft]`、`--dub <動画>`、`--guidance` と `--slg` の指定例を掲載。Comfy-Orgの未プルーニングcheckpoint対応、Hugging Face/Civitai URLの指定、ComfyUI向け8ノードも説明している。記事によれば、`--dub` は映像潜在を固定し音声だけを生成し、出力動画では元映像を再多重化する。これらは記事と作者文書に基づく説明で、独立実測の結果ではない。

## 裏取り・注意点

- 記事はv0.5.21を2026-12-14 23:45 JST公開とし、主要機能の説明元を作者のCLI文書としている。記事の筆者は自身の16GB×2環境では未実行と明記。`--extend`の例は `--extend intro.mp4:39 --frames 124`。機能の利用結果や性能は環境・モデル等に依存し得るため、実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および記事内で案内される作者のCLI文書: https://make-profit.net/2026/12/15/genai-lab-201-tela-v0-5-21-dec-14-59-commits-in-2-days-extend-seamless-video-audio-continuation-dub-lossless-video-to-audio-guidance-cfg-zero-star-apg-tcfg-slg-unpruned-comfy-org-checkpoints-hf-civita/

## 変更履歴

- 2026-12-26: 初回登録
