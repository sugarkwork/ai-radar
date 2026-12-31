---
name: "H3Depth for ComfyUI"
genre: "video-gen"
url: "https://github.com/Rowan3D/H3Depth"
repo: "Rowan3D/H3Depth"
license: "GPL-3.0"
stars: 26
language: "Python"
created: "2026-12-28"
updated: "2026-12-30"
forks: 3
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 2369
archived: false
flags: ["unverified"]
risk_notes: "README記載の品質・安定性・自動3D機能は作者の説明であり、独立した実機検証は確認していない。README末尾は途中で切れている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Machinedelusion/status/2138320962794000789"]
fetched_at: "2026-12-31T10:23:52.010835+00:00"
---

# H3Depth for ComfyUI

## 出来ること

- 作者のREADMEによると、MiniMax H3を使った動画の単眼深度推定、16-bit深度の動画またはPNG出力、任意の長さの動画処理、画像入力、深度からの3D動画生成に対応。ComfyUIアプリ形式と通常ノード形式を提供する。

## 目的・背景

- 動画向けに学習したMiniMax H3を基礎に、ComfyUI上で動画深度推定と自動3D処理を行うプロジェクト。READMEでは、単画像の品質にはばらつきがあり、画像だけが目的なら画像向けモデルが適すると説明している。

## 依存関係

- README記載の必須要件は、MiniMax H3対応とApp Modeを備えた最新のComfyUI、およびffmpeg。ComfyUI Manager経由の導入ではffmpegの小型版を含むと説明されている。

## 実行条件

- READMEの開発環境はRTX 4080 16 GBとシステムメモリ64 GB。モデル一式は約28 GBと記載。Owl3D Shiftモニター再生機能はWindowsと、英語設定済みのOwl3Dアプリが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodes内で `git clone https://github.com/Rowan3D/H3Depth` を実行し、ComfyUIを再起動する。リポジトリ内の `H3Depth.app.json` をComfyUIで開き、モデル不足の表示があれば「Download all」を押してから動画・画像またはフォルダーを読み込み「Run」を実行する。

## 変更履歴

- 2026-12-31: 初回登録
