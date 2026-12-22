---
name: "VRGameDevGirl’s AI Video Builder for ComfyUI"
genre: "video-gen"
url: "https://github.com/vrgamegirl19/comfyui-vrgamedevgirl"
flags: ["unverified"]
risk_notes: "ライセンスは独自のCommunity and Commercial License。添付READMEはライセンス節の途中で終了しており、具体的な商用利用条件は不明。追加モデルや外部ノードの要否はワークフローによって異なる。元投稿のGPU構成・生成時間は作者の報告であり、このリポジトリの動作保証ではない。 GitHub APIでライセンスを確認できていません。"
repo: "vrgamegirl19/comfyui-vrgamedevgirl"
stars: 983
forks: 140
open_issues: 9
size_kb: 478496
language: "JavaScript"
created: "2025-07-03"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 13
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134878261532393893"]
fetched_at: "2026-12-21T11:46:03.533682+00:00"
---

# VRGameDevGirl’s AI Video Builder for ComfyUI

## 出来ること

- ComfyUI内で音楽動画や短編映像をシーン単位で制作する。音声・SRT・歌詞などからプロジェクトを作り、絵コンテ、参照画像、動画生成、タイミング確認、最終結合を進められる。LTX 2.3とMiniMax H3向けの制作機能を提供するとREADMEは説明している。

## 目的・背景

- シーンの計画から生成、レビュー、組み立てまでを一つの制作画面で管理する。READMEでは短いプロジェクトから始め、長時間の生成前にシーンを確認することを推奨している。オーバーレイやトランジションなどの描画は別のH3 Studioが担当する。

## 依存関係

- ComfyUIと、その実行に使うPython環境が必要。手動導入ではrequirements.txtを使用する。ワークフローによって追加モデルやカスタムノードが必要。独立した顔修復・LLM・音楽などのノード群は別のVRGDG Custom Node Packで管理されている。

## 実行条件

- Windows portable版ではビルド依存関係が必要になる場合がある。READMEは古いWindows portable環境ではPython 3.12を推奨。RTX Video Super ResolutionにはNVIDIA RTX GPUとnvidia-vfxが必要で、未導入時はlanczosへ切り替わる。Seedance 2.5のAPI経由生成にはComfyUIアカウントとクレジットが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI ManagerのInstall Custom Nodesでvrgamedevを検索し、このリポジトリを導入する。
2. ComfyUIを再起動し、ブラウザーを強制再読み込みする。
3. VRGDG AI Video Builder UIノードを追加する。
4. プロジェクトを作成し、音声・SRT・シーンを追加する。
5. WizardまたはStoryboard Builderで計画し、シーン画像を承認して動画生成と最終結合を行う。

## 変更履歴

- 2026-12-22: 初回登録
