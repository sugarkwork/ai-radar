---
name: "Clapboard"
genre: "video-gen"
url: "https://github.com/ratneshjha/Clapboard"
repo: "ratneshjha/Clapboard"
license: "MIT"
stars: 80
language: "Python"
created: "2026-12-15"
updated: "2026-12-25"
forks: 13
open_issues: 0
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 7484
archived: false
flags: ["unverified"]
risk_notes: "READMEではMac/Linuxの手順も掲載されていますが、作者がテストしたのはWindowsのみと記載されています。作者の機能説明は独立した実機検証ではありません。Geminiの無料枠には制限があるとREADMEにありますが、具体的な上限やカード要否は記載されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2133016526320218249"]
fetched_at: "2026-12-26T06:56:05.802324+00:00"
---

# Clapboard

## 出来ること

- ストーリーをビート（シーン）に分け、台詞、静止画、MiniMax H3の動画クリップを作成して1本の映像にまとめるアプリ。登場人物・場所の参照写真や衣装計画を管理し、音楽の構成案とMiniMax Music用プロンプトも作成する。READMEでは、Ollama、Gemini、NVIDIA/OpenAI互換サービスを脚本執筆に、Qwen-Image 2.1、P-H3、Ideogramを静止画に、ComfyUIまたはfal.aiを動画生成に使う構成を案内。字幕はSRTで出力でき、DaVinci Resolve向けにクリップ、EDL、ショットリストを渡せると説明されている。

## 目的・背景

- 作者は、ストーリーからビート、台詞、静止画、動画クリップをつなげて完成映像にする用途として説明している。長尺映像での顔や音声の一貫性に課題が残るという情報は投稿者の説明であり、README中の独立した検証結果ではない。

## 依存関係

- ソースから実行する場合はPython 3とREADME記載のrequirements.txtを使用。動画生成にはComfyUIとMiniMax H3ワークフロー、またはfal.aiのAPIキーを使う構成が示されている。静止画生成はComfyUIの各画像ワークフローまたはIdeogram APIを利用可能。脚本にはOllamaとモデル、またはGemini等のAPIキーが必要。

## 実行条件

- WindowsではリリースのインストーラーまたはポータブルZIPを利用できるほか、ソースからはstart.batで起動する手順がある。Mac/LinuxはPython 3で仮想環境を作りrequirements.txtをインストールしてapp.pyを起動する手順が掲載されている。READMEはMac/Linuxについて「the author has only tested on Windows」と記載。ローカル生成では十分なメモリのGPUが必要になる場合があり、強力なGPUがない場合はクラウド構成を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsはリリースからインストーラーを取得して起動するか、ソースを展開してstart.batを実行。Setupタブで脚本用モデルを選び、ComfyUIのURLとワークフローを設定する。Storyタブにストーリーと人物・場所の写真を登録し、Storyboardタブでシーンを確認・承認した後、まずシーン1・2をレンダリングして確認し、残りをレンダリングして結合する。

## 変更履歴

- 2026-12-26: 初回登録
