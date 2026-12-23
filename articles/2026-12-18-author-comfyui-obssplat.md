---
name: "ComfyUI ノード ObsSplat 動画拡大とコマ補間"
genre: "article"
url: "https://vfx-desk.com/articles/comfyui-obssplat"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135258583474548795"]
fetched_at: "2026-12-23T22:30:16.872054+00:00"
---

# ComfyUI ノード ObsSplat 動画拡大とコマ補間

## テーマ

- ComfyUI-ObsSplat の導入と、動画の超解像・フレーム補間・手ぶれ補正を組み合わせる手順を解説する記事。ComfyUI Manager で ObsSplat を検索してインストールし、ComfyUI を再起動する方法や、custom_nodes への Git clone と requirements.txt の導入方法を紹介する。Windows Portable では同梱 Python を使う。

## 著者の主張

- 記事は空間倍率×2・×4・×6・×8、time_scale による最大8倍の時間補間を紹介する。手ぶれ補正を拡大後に置く理由として、補正前の画素とコマ間の微小な動きを細部復元に利用できることを挙げる。付属ワークフロー3本と、著者が確認した JSON では手ぶれ補正が既定で無効だったことも報告している。

## 裏取り・注意点

- 公式READMEは倍率、Linux・Windows、Manager・手動・Portable の導入方法、obs-splat>=0.1.1、拡大後の補正配置を説明する。モデルカードは重みの Apache-2.0 を明記する。出力コマ数は (入力コマ数−1)×time_scale＋1。出力動画の FPS は入力 FPS×time_scale に設定する。補正による細部への効果は作者の説明であり、独立実測は未確認。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元記事 https://vfx-desk.com/articles/comfyui-obssplat
公式README https://github.com/latrixlabs/ComfyUI-ObsSplat
公式モデルカード https://huggingface.co/LatrixLabs/obs-splat

## 変更履歴

- 2026-12-23: 初回登録
