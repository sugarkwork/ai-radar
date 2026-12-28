---
name: "ChorusCut"
genre: "video-gen"
url: "https://github.com/drphero/ChorusCut"
repo: "drphero/ChorusCut"
license: "GPL-3.0"
stars: 14
language: "C++"
created: "2026-11-23"
updated: "2026-11-23"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 40
size_kb: 5643
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2125395795432341687"]
fetched_at: "2026-12-28T09:30:00.596056+00:00"
---

# ChorusCut

## 出来ること

- 楽曲の歌詞を単語単位でアラインし、ショットの計画、映像生成素材の管理、NLE形式のタイムライン編集を行うデスクトップ音楽ビデオ編集ツールです。READMEによると、ComfyUIで生成した素材を取り込み、H.264 MP4へのレンダリングまたはFCP7 XMLへの書き出しができます。

## 目的・背景

- READMEでは、生成ショットやリップシンク、カットを個別のプロンプトやファイルで管理すると、タイミングや編集内容がずれやすい課題を挙げています。ChorusCutは楽曲、単語単位の歌詞、制作計画、参照素材、生成テイク、編集内容をローカルのプロジェクトフォルダーにまとめる設計と説明されています。

## 依存関係

- 歌詞アラインメントや映像生成などのGPU処理には、接続先としてユーザー自身のComfyUI環境を使うとREADMEに記載されています。アラインメント用のComfyUIノードパックとしてComfyUI-ChorusCutを案内しています。

## 実行条件

- READMEの記載では、現時点の対応環境はmacOS（Apple Silicon）です。WindowsとLinuxは予定とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある基本の流れは、楽曲を新規プロジェクトへ読み込み、歌詞と対応言語を入力してAlignを実行し、Planでショットを計画、ComfyUIで生成した素材を取り込んでタイムライン編集する手順です。最後にH.264 MP4をレンダリングするか、FCP7 XMLを書き出します。

## 変更履歴

- 2026-12-28: 初回登録
