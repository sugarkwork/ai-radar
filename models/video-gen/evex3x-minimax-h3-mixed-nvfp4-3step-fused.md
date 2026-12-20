---
name: "MiniMax H3 Mixed NVFP4 3-Step Fused"
genre: "video-gen"
url: "https://huggingface.co/EveX3X/Minimax-H3-mixed-nvfp4-3step-fused"
license: "不明"
flags: ["unverified"]
risk_notes: "ライセンスと利用制限は確認できず不明。RTX 30/40シリーズの動作は作者の見込みで、機種別の動作保証や最低VRAM・RAMは不明。unverified（実用・再現性未確認）。"
model: "EveX3X/Minimax-H3-mixed-nvfp4-3step-fused"
downloads: 0
likes: 8
created: "2026-12-20"
updated: "2026-12-20"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/mapte_fireball/status/2134656682580177321"]
fetched_at: "2026-12-20T21:43:28Z"
---

# MiniMax H3 Mixed NVFP4 3-Step Fused

## 出来ること

- 作者は3ステップの混合モデルとして公開し、RTX 5050で単一パスの動画生成を行ったと報告している。

## 目的・背景

- 作者は8GB VRAMを意識した軽量な動画生成モデルと説明している。主要部分はW6A8で、一部のブロックにNVFP4を使用すると述べている。

## 収録ファイル

- H3-3STEP-NVFP4.safetensors。配布ページ表示15.2 GB。SHA-256は628ce726dc9c63042863518b54fcc1c38f3a82c2e4847dd24c7007aa5a91d099。作者はテスト用ComfyUIワークフローをPastebinで共有している。

## 実行条件

- 作者はRTX 5050での生成と、ColabのT4で高RAM設定を使用したテストを報告。RTX 30/40シリーズは作者の動作見込みにとどまる。必要な総RAM、ComfyUIの最低バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のReddit投稿にあるTest WorkflowからJSONを参照し、ComfyUIで読み込む。モデル選択をH3-3STEP-NVFP4.safetensorsと照合する。公開JSONには映像・音声VAEの参照がある。

## 変更履歴

- 2026-12-20: 初回登録
