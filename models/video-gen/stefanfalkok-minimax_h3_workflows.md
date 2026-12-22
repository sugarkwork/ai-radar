---
name: "MiniMax H3 Workflows"
genre: "video-gen"
url: "https://huggingface.co/StefanFalkok/Minimax_H3_Workflows"
model: "StefanFalkok/Minimax_H3_Workflows"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。投稿が示す Turbo LoRA の切替時の具体的な接続位置は、取得できた資料では確認できなかった。必要なカスタムノードの全一覧、OS・GPU・VRAM の最低条件は不明。外部モデルの利用条件は各配布元で確認が必要。"
downloads: 0
likes: 4
created: "2026-08-27"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2134902021434278323"]
fetched_at: "2026-12-22T14:14:16Z"
---

# MiniMax H3 Workflows

## 出来ること

- 作者によると、MiniMax H3 の FL2VA と Ref2Video 用ワークフローに Turbo LoRA ノードを収録。首尾フレームと動画参照の構成を比較する際に利用できる。生成結果や速度は独立確認していない。

## 目的・背景

- MiniMax H3 の用途別ワークフローを ComfyUI のノード構成として参照するための配布物。投稿では、首尾フレームと動画参照を切り替える際の Turbo LoRA の読み込み位置の比較に紹介されている。

## 収録ファイル

- 配布先の Minimax H3 フォルダーには Minimax H3 I2V.json、Minimax H3 Ref2V.json、Face Refiner V2V.json、Minimax H3 Base Prompt generator.json、Minimax H3 Ref2V Prompt generator.json、Minimax H3 Live Wallpaper Prompt generator (Copy).json が掲載されている。

## 実行条件

- 作者はモデルの取得先として Comfy-Org/MiniMax-H3 を指定。配布ページのライセンス表示は Apache 2.0。外部モデルや追加ノードの条件は別途確認する。実行環境の最低仕様は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 用途に合う JSON を配布ページから取得し、ComfyUI に読み込む。作者指定の MiniMax H3 モデルを用意し、各ローダーのモデル名と Turbo LoRA ノードの接続を確認する。首尾フレーム用と参照動画用の構成はそれぞれのワークフローで確認する。作者は作例へのリンクも配布ページに掲載している。

## 変更履歴

- 2026-12-22: 初回登録
