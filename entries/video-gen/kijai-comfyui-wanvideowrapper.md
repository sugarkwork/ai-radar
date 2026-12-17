---
name: "ComfyUI-WanVideoWrapper"
genre: "video-gen"
url: "https://github.com/kijai/ComfyUI-WanVideoWrapper"
repo: "kijai/ComfyUI-WanVideoWrapper"
license: "Apache-2.0"
stars: 6868
language: "Python"
created: "2025-02-25"
updated: "2026-11-13"
forks: 729
open_issues: 1293
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 34575
archived: false
flags: ["unverified"]
risk_notes: "元投稿の「すべて無料」「Runwayの契約が不要」という主張は、対象リポジトリのREADMEでは確認できない。利用料金や各モデルの利用条件もこの資料からは不明。作者自身がコードはwork in progressで問題が起こりうると説明している。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/heybhumi_/status/2133034354582659127"]
fetched_at: "2026-12-17T05:21:08.001522+00:00"
---

# ComfyUI-WanVideoWrapper

## 出来ること

- WanVideoおよび関連モデル用のComfyUIカスタムノード。READMEでは、WanAnimate、ReCamMaster、VACEなど複数の追加モデルに対応すると説明している。GGUFモデルもメインのモデルローダーで読み込める。作者は、ネイティブ機能にないモデルや機能を比較的早く試すための個人的な実験環境と位置付け、work in progressで問題が起こりうると述べている。

## 目的・背景

- 作者によると、ComfyUI本体の複雑さから、新しいモデルや機能を単体のwrapperへ実装する方が簡単で早い場合があるため、このリポジトリを公開している。ネイティブ実装にない機能を試すためのものと説明している。

## 依存関係

- ComfyUI環境が必要。リポジトリをcustom_nodesフォルダーに配置し、同梱のrequirements.txtから依存関係をインストールする。使用するモデルに応じて、テキストエンコーダー、クリップビジョン、トランスフォーマー、VAEのモデルファイルも必要。

## 実行条件

- README記載の基本手順は、リポジトリをComfyUIのcustom_nodesフォルダーへcloneし、`pip install -r requirements.txt`を実行すること。ComfyUI_windows_portableでは、`python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\ComfyUI-WanVideoWrapper\requirements.txt`を実行する。モデル配置先は、テキストエンコーダーが`ComfyUI/models/text_encoders`、クリップビジョンが`ComfyUI/models/clip_vision`、トランスフォーマーが`ComfyUI/models/diffusion_models`、VAEが`ComfyUI/models/vae`。READMEは必要なハードウェア条件を明記していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUIの`custom_nodes`フォルダーにcloneする。2. リポジトリの`requirements.txt`を使って依存関係をインストールする。3. 使用するモデルをREADMEに示されたComfyUIのモデルフォルダーへ配置する。READMEには利用可能なモデルの配布先も案内されている。

## 変更履歴

- 2026-12-17: 初回登録
