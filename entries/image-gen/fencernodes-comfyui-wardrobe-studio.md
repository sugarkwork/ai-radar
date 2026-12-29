---
name: "ComfyUI Wardrobe Studio"
genre: "image-gen"
url: "https://github.com/FencerNodes/ComfyUI-Wardrobe-Studio"
repo: "FencerNodes/ComfyUI-Wardrobe-Studio"
stars: 3
forks: 1
open_issues: 0
size_kb: 14141
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2137839910807871717"]
fetched_at: "2026-12-29T18:09:13.445829+00:00"
---

# ComfyUI Wardrobe Studio

## 出来ること

- ComfyUI上で衣装カード、素材、色を選び、衣装を表す文字列を出力できる。READMEによると、プリセットや履歴、ランダム衣装、キャラクターシート用プロンプトの作成にも対応する。プレビュー画像の生成には対応モデルやワークフローを別途用意する。

## 目的・背景

- 作者は、長いプロンプトを直接編集する代わりに、衣装を視覚的に組み立てるツールとして説明している。出力は文字列であり、画像生成モデルやサンプラーは利用者がワークフローで管理する構成。

## 依存関係

- ComfyUI用カスタムノード。READMEはPython側の依存ライブラリをPillowのみと記載し、手動導入時にはrequirements.txtからのインストールを案内している。

## 実行条件

- READMEのバッジはPython 3.10以上を示す。プレビュー画像を新たに生成する場合は、インストール済みの対応モデル、または対応するComfyUI API形式のワークフローを選択する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ComfyUI-ManagerのCustom Nodes Managerで「ComfyUI Wardrobe Studio」を検索してインストールし、ComfyUIを再起動する。Wardrobe Studioノードを追加し、衣装を選んでwearing出力をCharacter Prompt & Layout BuilderまたはCLIPTextEncodeへ接続する。

## 変更履歴

- 2026-12-29: 初回登録
