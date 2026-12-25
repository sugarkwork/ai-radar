---
name: "Geiru Cutting Room"
genre: "video-gen"
url: "https://github.com/roycho87/geiru_cutting_room"
repo: "roycho87/geiru_cutting_room"
license: "GPL-3.0"
stars: 42
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-25"
forks: 8
open_issues: 0
commits_30d: 48
commit_cadence: "daily"
commits_90d: 48
size_kb: 6413
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある音声の部分再生成、音声Latentの直接出力、ChatterBoxによる声質変換、Whisper文字起こしの各機能は、確認できたREADME本文では個別に確認できない。READMEの記載範囲を超える機能としては未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2133323851987873982"]
fetched_at: "2026-12-25T14:13:07.560143+00:00"
---

# Geiru Cutting Room

## 出来ること

- READMEでは、ComfyUIでMiniMax H3の長い動画をショットまたはウィンドウ単位で制作するノード群として紹介されている。Geiru Audio Splitterは長い音声トラックの読み込み・録音・編集・分割に対応し、Video Splitterは長い動画のトリミング、クロップ、マスク、分割に対応する。Clip Combinerは完成したショット動画を結合し、継ぎ目のオーバーラップを除いて音声をブレンドすると説明されている。

## 目的・背景

- プロンプトや参照メディアを動画全体のウィンドウ／クリップ単位で管理し、ショットごとの生成と編集を行うためのComfyUIノード群。READMEは、音声や動画をH3の長さに合わせてショット単位に分ける用途を説明している。

## 依存関係

- READMEの導入手順では、リポジトリをComfyUI/custom_nodesにcloneし、ComfyUI付属のPythonでrequirements.txtのライブラリをインストールする。SAM 3ノードとチェックポイントはVideo SplitterのAuto Maskで使う。Separate（Demucs）、Transcribe（Whisper）、voice changer（ChatterBox）は内蔵と記載され、初回利用時に各モデルをダウンロードするとされている。

## 実行条件

- ComfyUIのcustom_nodesディレクトリに配置してComfyUIを再起動し、README記載のrequirements.txtをインストールする。Auto Maskを使う場合はComfyUI内蔵のSAM 3ノードとmodels/checkpoints内のSAM 3.1チェックポイントが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesへ移動して `git clone https://github.com/roycho87/geiru_cutting_room` を実行し、ComfyUIを再起動する。その後、ComfyUI付属Pythonで `pip install -r ComfyUI/custom_nodes/geiru_cutting_room/requirements.txt` を実行する。READMEではComfyUI ManagerとComfy Registryでも依存ライブラリを導入できるとしている。

## 変更履歴

- 2026-12-25: 初回登録
