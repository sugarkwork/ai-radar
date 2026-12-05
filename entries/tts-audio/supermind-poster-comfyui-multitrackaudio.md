---
name: "ComfyUI MultiTrack Audio"
genre: "tts-audio"
url: "https://github.com/supermind-poster/ComfyUI-MultiTrackAudio"
repo: "supermind-poster/ComfyUI-MultiTrackAudio"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 162
archived: false
flags: ["unverified"]
risk_notes: "話者検出にはpyannote.audioとHugging Face上のモデル利用条件への同意、アクセストークンによるモデル取得が必要。READMEに記載された機能説明であり、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/wildmindai/status/2124777722790732136"]
fetched_at: "2026-11-23T12:37:42.273324+00:00"
---

# ComfyUI MultiTrack Audio

> 出典の確認日時: 2026-11-23 12:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ComfyUIのAudio Timelineノードで、音声・動画ファイルの音声トラックをタイムライン表示し、必要な区間の選択・トリミング・並べ替えを行える。話者検出結果はレーン上で編集し、話者別の音声出力を作成できる。検出機能を使わず、元ファイルの他トラックを出力するモードもある。任意でMKA/MOVに複数音声ストリームを保存できる。

## 目的・背景

- READMEは、ComfyUI標準ローダーが最初の音声ストリームのみを読み込む点を挙げ、全トラックの表示・出力や会話の話者別分割を目的として説明している。

## 依存関係

- 基本機能にはPyAV（av）、numpy、soundfileが必要。話者検出には追加でpyannote.audioとspeaker-diarization-community-1モデルが必要で、モデル利用条件への同意とHugging Faceアクセストークンによる取得が案内されている。

## 実行条件

- ComfyUIのcustom_nodes配下に配置し、ComfyUIで使うPython環境にrequirements.txtの依存関係を導入して再起動する。タイムライン表示にはブラウザーのハードリロードも必要。話者検出は任意機能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesでリポジトリを取得し、ComfyUIのPython環境でrequirements.txtを導入して再起動する。Audio Timelineノードをaudioカテゴリから追加し、音声ファイルを選ぶかLoad Audioノードをaudio_inに接続してワークフローを一度実行する。話者検出を使う場合はREADME記載の追加依存関係とモデル取得手順を実施する。

## 変更履歴

- 2026-12-05: 初回登録
