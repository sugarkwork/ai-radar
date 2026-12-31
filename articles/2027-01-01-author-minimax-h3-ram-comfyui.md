---
name: "MiniMax H3のRAM不足をComfyUIの起動設定変更で軽減する手順"
genre: "article"
url: "https://make-profit.net/2026/12/31/genai-lab-292-minimax-h3-ram-shortage-comfyui-disable-dynamic-vram-remove-free-ram-1-4gb-to-38gb-15s-22min-rtx-5060-ti-single-gpu-dec-2026/"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "空きRAMや生成時間の数値、画質への影響は記事著者による報告で、独立した実機検証は未確認。環境や設定による再現性も未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Phantom_202601/status/2138516021933949169"]
fetched_at: "2026-12-31T19:54:33.699325+00:00"
---

# MiniMax H3のRAM不足をComfyUIの起動設定変更で軽減する手順

## テーマ

- MiniMax H3をComfyUIで動かす際のRAM使用量について、起動引数 --disable-dynamic-vram を外す方法を紹介する記事。

## 著者の主張

- 著者は、RAM 64GB環境で同引数を外したところ、15秒動画の生成時にComfyUIのRAM使用量が51GBから12GBに、空きRAMが1.4GBから38GBになったと報告。GPU 1枚での生成時間は2時間28分から21分44秒になったとしている。これらは記事著者の実測報告であり、独立検証結果ではない。

## 裏取り・注意点

- 記事にある手順は、ComfyUI起動用の.batを開き、起動コマンドから --disable-dynamic-vram を削除して保存し、起動時の表示でDynamic VRAMが無効化されていないことを確認するというもの。著者は、元ファイルを残しておく方法や、設定変更後に停止する場合の対処も記載している。数値結果と環境依存の挙動は著者の報告で、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/31/genai-lab-292-minimax-h3-ram-shortage-comfyui-disable-dynamic-vram-remove-free-ram-1-4gb-to-38gb-15s-22min-rtx-5060-ti-single-gpu-dec-2026/

## 変更履歴

- 2026-12-31: 初回登録
