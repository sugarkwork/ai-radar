---
name: "Style Atlas for ComfyUI"
genre: "prompt-design"
url: "https://github.com/atlasimp/Style_Atlas"
repo: "atlasimp/Style_Atlas"
license: "unknown"
stars: 72
language: "Python"
created: "2026-10-29"
updated: "2026-12-14"
forks: 9
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 15
size_kb: 3683
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・収録数・対応モデルは作者側の説明であり、実用性や再現性は未確認。ライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2132753562786554169"]
fetched_at: "2026-12-26T10:40:25.866881+00:00"
---

# Style Atlas for ComfyUI

## 出来ること

- READMEでは、Style AtlasをComfyUI用の5つのノードとして説明している。Character Atlasでキャラクター、Setting Atlasで場所、Style Atlasで画風、Atlas Presetで一括プリセットを選び、プロンプトを組み立てられる。サムネイル用ノードも含む。作者の説明では、Style Atlasに画風1,660種、詳細な画風1,025種、作家692人、Atlas Presetに212種を収録。長文形式はKrea 2、Flux、Qwen-Image、Kroma向け、短縮形式はSDXL、Pony、Illustrious向けとしている。これらの機能・対応の実用性は独立確認していない。

## 目的・背景

- READMEは、手入力の代わりにドロップダウンから選択して、自然文形式のプロンプトを段階的に作るツールとして紹介している。Excelファイルを編集して選択肢を追加できるとも説明している。

## 依存関係

- READMEに記載された依存関係はopenpyxl。ComfyUIを実行するPython環境にインストールする手順が示されている。

## 実行条件

- ComfyUIのcustom_nodes/にStyle_Atlasフォルダを置き、openpyxlをインストールしてComfyUIを再起動する手順。Windowsのポータブル版ではpython_embeded\python.exeを使う例がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順に従い、ComfyUI/custom_nodes/へフォルダを配置するかGitHubからcloneし、ComfyUIのPython環境にopenpyxlをインストールして再起動する。キャンバスを右クリックし、Add Node › Style Atlasからノードを追加する。簡易利用ではAtlas Presetを追加し、workflow_presetとvariationを選び、prompt出力をCLIP Text Encodeへ接続する。

## 変更履歴

- 2026-12-26: 初回登録
