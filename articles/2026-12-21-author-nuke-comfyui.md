---
name: "Nuke の中で ComfyUI を動かす無料ツール"
genre: "article"
url: "https://vfx-desk.com/articles/yt-eggjkl9r8ie"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2136345455298793581"]
fetched_at: "2026-12-25T12:13:37.112636+00:00"
---

# Nuke の中で ComfyUI を動かす無料ツール

## テーマ

- Nuke 内のブラウザーパネルで ComfyUI を使い、Nuke のノード画像を送信して、保存された結果を Read ノードとして受け取る方法。Windows 10/11 向けで、ComfyUI 本体とモデルは別途必要。

## 著者の主張

- 記事によると、SendToComfyUI ノードから現在フレームまたは範囲を送れ、形式は Auto・16-bit PNG・EXR・MOV・MP4 から選択できる。ワークフローの保存結果は Read ノードとして追加され、連番は1つの Read ノードにまとまる。ComfyUI の起動・停止も Nuke 内の Launcher から行える。

## 裏取り・注意点

- 記事は配布フォルダの README と PyNukeLab の動画・概要欄の説明を出典としている。記事が記す作者の試用環境は Nuke 17 搭載の PC 1台で、送信は Load Image、受け取りは画像と連番。動画・フォルダ・EXR 用 Load ノードへの送信の一部と、MP4 の Read ノード受け取りは未試験とされる。これは記事・作者側の説明であり、独立した動作検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK の記事（2026-12-21）。記事内に PyNukeLab の紹介動画と Google Drive 配布フォルダへのリンクがある。

## 変更履歴

- 2026-12-25: 初回登録
